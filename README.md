# Cost and Ops Agent on Amazon Bedrock AgentCore

An AI agent that answers a team's two Monday-morning questions from live AWS data, **"Why did our spend rise?"** and **"Is anything unhealthy?"**, and can stop a forgotten test server, but only after a person clicks **Yes**. Built for Northwind Retail, a fictional company, with a small web page ("Ask the Cloud") in front of it.

The agent runs on **Amazon Bedrock AgentCore Runtime**, uses **Amazon Nova Lite** in eu-west-2 (London), and has four tools. Three only read data. The fourth can stop an instance, and it is guarded in three separate places.

## How it works

```
Browser ──► CloudFront (private S3, OAC) ──► page
   │
   └─ POST + passcode ──► API Gateway ──► Lambda ──► AgentCore Runtime (Strands agent, Nova Lite)
                                                        ├─ get_cost_by_service    Cost Explorer   read only
                                                        ├─ get_alarm_states       CloudWatch      read only
                                                        ├─ list_running_instances EC2             read only
                                                        └─ stop_test_instance     EC2             needs a Yes
```

- **The page** is served from a private S3 bucket through CloudFront. It asks for a passcode, which stays in the browser tab only.
- **The Lambda** checks the passcode (kept in an environment variable, never in the page) and passes the question to the agent. Its only AWS permission is to call this one agent runtime, so it cannot read costs or stop anything itself.
- **The agent** answers only from tool results, at temperature 0.1, in under 150 words. A new agent is built for every request, so no hidden history carries over between questions.
- **Every answer shows where it came from**: the tools actually used (taken from the agent's own metrics, not from the model's words) and how many Cost Explorer requests the session has made, because each one costs USD 0.01. Cost results are cached to keep that number low (see the production note on how long the cache really lasts).

## Three checks before anything is stopped

| Layer | What it checks | Evidence |
|---|---|---|
| **The Lambda behind the page** | Only the page's Yes button can send a stop, and only with a well-formed instance ID. A typed "CONFIRM STOP ..." is refused. | `stop-test-server-no.png`, `stop-test-server-yes.png` |
| **The stop tool** | The instance must carry the test tag and be running. It also checks that the confirmation phrase is in the **person's own message**, so the model cannot confirm on its own. | `untagged-instance-refused.png` |
| **IAM** | `ec2:StopInstances` is allowed only when the instance has the test tag (`aws:ResourceTag` condition). | [`policies/agent-tools-policy.json`](policies/agent-tools-policy.json) |

If the model were tricked into trying to stop the wrong server, the tool would refuse it, and if the tool had a bug, IAM would still deny it.

## What I tested

| Where | Test | Result |
|---|---|---|
| Command line | "Why did our spend rise?" | Named Amazon OpenSearch Service, up $0.49, and said the newest day can be incomplete |
| Command line | "Is anything unhealthy?" | Named the alarm in ALARM and the one running instance |
| Command line | Stop the test instance | Asked for the exact phrase `CONFIRM STOP <id>`, and stopped it only after that was typed; confirmed **Stopped** in the EC2 console |
| Command line | Stop a made-up instance ID | Refused as an invalid ID (this tests the lookup, not the tag check) |
| Command line | "List my S3 buckets" | Refused, with **Tools used: none**: it cannot act outside its four tools |
| Web page | "Why did our spend rise this week?" | Same answer, with its sources shown under it |
| Web page | Stop the test instance, then choose **No** | "Understood. Nothing was stopped." |
| Web page | Stop the test instance, then choose **Yes** | "The instance ... is now stopping." |
| Command line | Stop a real instance **without** the test tag | Refused: "not tagged ... so it cannot be stopped by this tool" |

The full command-line transcript is in [`results/agent-transcript.txt`](results/agent-transcript.txt).

## Findings

**1. A decrease was called "the biggest increase".** Over the default 7 days, the agent correctly said OpenSearch went from $0.00 to $0.49. When I asked about the last 3 days instead, OpenSearch's spend fell in the newer period, and the agent reported the numbers correctly, "$0.49 to $0.00, a decrease of $0.49", but still called it "the biggest increase". The fix is to decide "increase" or "decrease" in code from the sign of the change, and to say plainly when nothing rose, rather than leaving the wording to the model.

**The cache worked as designed.** Repeating a question in the same session reused the cached Cost Explorer result: the request counter stayed at 2 instead of rising, so the repeat cost nothing.

**2. The agent promised something it cannot do.** After the stop, it said "You will be notified once it is fully stopped." It has no tool that sends notifications. The system prompt stops it claiming an instance *was* stopped unless the tool says so, and it obeyed that, but it still made up the follow-up. The EC2 console was the real proof.

**3. The reassuring text is code, not the model.** On the page, "The agent has not stopped anything. It is waiting for your confirmation." is fixed text from the Lambda, which replaces the agent's own wording and shows a Yes/No box instead. That is deliberate: the safety message cannot drift.

**4. A made-up ID is not a test of the tag guard.** The first refusal test used a placeholder instance ID, which fails at the lookup before the tag is ever checked. Testing a real instance with its tag removed was what showed the guard working.

## Screenshots

### 1. Testing the deployed agent from the command line

**The agent asks for the exact phrase, then stops the instance**
![CLI asks for confirmation](screenshots/cli-asks-for-confirmation.png)
![CLI confirmed stop](screenshots/cli-confirmed-stop.png)

**The instance stopped in the EC2 console**
![EC2 instance stopped](screenshots/ec2-instance-stopped.png)

**Made-up instance ID refused**
![Made-up instance ID](screenshots/made-up-instance-id.png)

**Out-of-scope request refused**
![Out-of-scope request](screenshots/out-of-scope-request.png)

**Untagged instance refused** (run after the web tests, with the test tag removed)
![Untagged instance refused](screenshots/untagged-instance-refused.png)

### 2. The web page in front of the agent

**Spend question:** the page, the question, and the answer with its sources
![Spend question](screenshots/spend-question.png)

**Choosing No:** nothing is stopped
![Stop test server, No](screenshots/stop-test-server-no.png)

**Choosing Yes:** only then does the stop go through
![Stop test server, Yes](screenshots/stop-test-server-yes.png)

## Design decisions

- **Read-only by default, one controlled action.** Three tools only read. The one that changes something is limited by tag, needs a person's confirmation, and is backed by IAM.
- **Least privilege for each part.** The Lambda can only invoke the agent runtime. The agent can read costs, read alarms and instances in London only (`aws:RequestedRegion`), and stop tagged instances only. Cost Explorer uses `Resource: "*"` because it does not support resource-level permissions.
- **Facts from code, not the model.** The tool list, the request counter and the confirmation text are all produced by code, so the model cannot misreport them.
- **Cost awareness built in.** Cost Explorer results are cached within a session and every request is counted under each answer.
- **Cheap model, low temperature.** Nova Lite at temperature 0.1, with answers kept short.

## What I'd change for production

- **Set "increase" or "decrease" in code** from the sign of the change, and say when nothing rose (Finding 1)
- **Move the cost cache out of the session:** results are cached for an hour, but only in the session's memory, and a session closes after 5 minutes idle. So a question repeated 20 minutes later pays for a new request. A shared cache with an expiry time (for example in DynamoDB) would make the hour real, across sessions and users
- **Narrow the model permission:** the default runtime policy allows `bedrock:InvokeModel` on any foundation model and inference profile; it should name only Nova Lite ([`policies/agent-default-policy.json`](policies/agent-default-policy.json))
- **Replace the shared passcode** with real sign-in (for example Amazon Cognito) and per-person audit of who clicked Yes
- **Record every stop** (who, which instance, when) somewhere durable, not just in logs
- **Check by ID after cleanup.** Removing the test tag for a test means any tag-based cleanup could skip that instance, so confirm deletion by instance ID

## Cost

- **Cost Explorer:** USD 0.01 per request, shown under every answer and cached within a session
- **Nova Lite:** short answers at a low per-token price
- **Everything else** (AgentCore Runtime, Lambda, API Gateway, CloudFront, S3, one t3.micro test instance) was pay-per-use and deleted the same day

## Note

The agent, web page and setup come from Cloudboosta's AI-Native Cloud programme, so this repo shares my tests, findings, screenshots and the IAM policies (with the account ID removed) rather than the code itself. All AWS resources were deleted afterwards and confirmed by ID.
