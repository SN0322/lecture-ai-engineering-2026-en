# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line: `Plan: 36 to add, 0 to change, 0 to destroy.` (inferred from STEP 4 `36 added`; raw STEP 3 excerpt not retained)
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text

```

- STEP 4 final apply line: Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 `cloudfront_distribution_id`: E3JJETI4Q5RXAO
- STEP 5 unauthenticated API result (first curl line): x-amzn-errortype: UnauthorizedException / {"message":"Unauthorized"} (HTTP 401; header status line not captured in curl output)
- STEP 5 Lambda logs (filtered using the command in the exercise)

2026-12-01T03:59:03.067000+00:00 2026/12/01/[$LATEST]d260ce304f3740438bc7d0c3a593930a Using model: us.amazon.nova-lite-v1:0 2026-12-01T03:59:07.593000+00:00 2026/12/01/[$LATEST]d260ce304f3740438bc7d0c3a593930a Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda is a serverless computing service provided by Amazon Web Services (AWS) that enables users to run code in response to events without the need to provision or manage servers. It automatically executes code in response to triggers such as changes to data, shifts in system state, or user actions, allowing developers to focus solely on writing and optimizing their code."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 72, "totalTokens": 82, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T03:59:07.595000+00:00 2026/12/01/[$LATEST]d260ce304f3740438bc7d0c3a593930a REPORT RequestId: e61182f0-26f1-4633-8bd4-212cc9d593c4    Duration: 6335.29 ms    Billed Duration: 6672 ms        Memory Size: 128 MB Max Memory Used: 92 MB  Init Duration: 336.44 ms

- Observations and questions:
Cognito authorizer blocks unauthenticated POST /chat requests at API Gateway before Lambda runs (UnauthorizedException), while signed-in CloudFront requests invoke Lambda and log model ID, token usage, and cold-start/billed duration in CloudWatch.

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress (Basic / Implementation / Advanced 1 / Advanced 2): Basic, Implementation, Advanced 1, and Advanced 2 (2-1 and 2-2) completed.
- Work performed: Deployed SimpleChat (36 resources) via Terraform; tested Nova Lite and compared Nova Micro in Implementation; tested Google Gemini (gemini-3.5-flash-lite) via Secrets Manager in Advanced 1 and restored Bedrock; implemented Lambda versioning and live alias routing for manual canary/promotion/rollback (2-1) and agent-assisted canary/rollback with approval gates (2-2); destroyed AWS resources and deleted the Terraform state bucket.
- Basic results 
    - operation & access: CloudFront serves the S3 static frontend with no public sign-up tab; API Gateway enforces Cognito authentication (UnauthorizedException without a token).
    - architecture: CloudFront (CDN) + S3 (static web & Terraform state) + Cognito (auth) + API Gateway (REST /chat) + Lambda (simplechat-chat) + Amazon Bedrock (us.amazon.nova-lite-v1:0) + CloudWatch Logs.
    - monthly inference estimate: At 100 users × 10 questions/day × 20 days = 20,000 requests/month using measured STEP 5 usage (10 input tokens, 72 output tokens per request → 200,000 input tokens and 1,440,000 output tokens/month on us.amazon.nova-lite-v1:0), estimated Bedrock cost is 200,000 × [input rate] + 1,440,000 × [output rate] (excludes Lambda, API Gateway, CloudFront, S3, and CloudWatch charges).
- Where you used AI and what you verified yourself: Used AI to explain Terraform/alias mechanics, parse plans/logs, and run the 2-2 canary/rollback workflow under approval gates; independently inspected Terraform plans, verified unauthenticated API errors, browser chat responses, aws lambda get-alias output, CloudWatch logs, and teardown results.
- Observations and questions: Always inspect Terraform plans before applying, and validate response text and stopReason in CloudWatch rather than relying only on HTTP/Lambda success or lower latency.

### Implementation

- Change and reason: Changed model_id in terraform.tfvars from "us.amazon.nova-lite-v1:0" to "us.amazon.nova-micro-v1:0" to compare response quality, latency, and token usage via an in-place Lambda environment update.
- Plan differences (final line and changed resources): Plan: 0 to add, 1 to change, 0 to destroy. (Apply complete! Resources: 0 added, 1 changed, 0 destroyed.) — updated aws_lambda_function.chat in place (environment.variables["MODEL_ID"] changed from us.amazon.nova-lite-v1:0 to us.amazon.nova-micro-v1:0, plus output model_id).
- Before/after results for the same question (Explain what AWS Lambda is in two sentences.):
    - Before (us.amazon.nova-lite-v1:0): Two-sentence explanation covering event-driven execution without managing servers; 10 input / 72 output (82 total) tokens; Duration: 6335.29 ms (Billed: 6672 ms, Init: 336.44 ms, Max Memory: 92 MB)
    - After (us.amazon.nova-micro-v1:0): Concise two-sentence explanation mentioning automatic scaling and pay-per-compute-time; 10 input / 46 output (56 total) tokens; Duration: 5974.00 ms (Billed: 6353 ms, Init: 378.24 ms, Max Memory: 92 MB).
- Rollback procedure and result: Restored model_id = "us.amazon.nova-lite-v1:0" in terraform.tfvars, reviewed and applied the Terraform plan (0 to add, 1 to change, 0 to destroy), and confirmed CloudWatch logged Using model: us.amazon.nova-lite-v1:0.

### Advanced 1

- Provider and model: Google Gemini API (gemini-3.5-flash-lite).
- API details (authentication and request/response format): POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent with Content-Type: application/json and x-goog-api-key header; mapped Bedrock messages (assistant role) and inferenceConfig.maxTokens to Gemini contents/parts (model role) and generationConfig.maxOutputTokens, parsing candidates[0].content.parts[0].text and usageMetadata.
- How the API key was provided (omit the key): Stored in AWS Secrets Manager (simplechat/gemini-api-key), retrieved at runtime by Lambda via secretsmanager:GetSecretValue using the secret ARN passed in GEMINI_API_KEY_SECRET_ARN (never hardcoded or committed to Git).
- Observed failure and evidence for its cause and fix: Direct Gemini API request succeeded (finishReason: "STOP"), and Lambda integration ran cleanly with Loaded Gemini API key from Secrets Manager and finishReason: "STOP" in CloudWatch logs; no runtime error occurred during testing.
- Results (for example Lambda logs): Direct curl test with "Tell me the story of Momotaro in three lines." returned a three-line Momotaro story (finishReason: "STOP", 13 prompt / 102 candidates / 115 total tokens). In CloudWatch logs via Lambda (python3.14), "Explain what AWS Lambda is in two sentences." returned a two-sentence answer (finishReason: "STOP", 10 input / 55 output / 65 total tokens, Duration: 2935.77 ms, Billed Duration: 3291 ms, Init Duration: 355.22 ms), followed by "Summarize that in five words." ("Run code without managing servers.", 74 input / 6 output / 80 total tokens, Duration: 414.95 ms, Billed Duration: 415 ms).
- Restoration before Advanced 2 (final plan line and `Using model:`): Restored simplechat/lambda/index.py and simplechat/terraform/lambda.tf, set model_id = "us.amazon.nova-lite-v1:0", and applied the plan (Plan: 1 to add, 1 to change, 1 to destroy. — creating aws_iam_role_policy.chat_lambda_bedrock, destroying aws_iam_role_policy.chat_lambda_gemini_secret, and updating aws_lambda_function.chat in place), verifying Using model: us.amazon.nova-lite-v1:0 in CloudWatch.

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green: 0 failed invocations, Green warm latency less than or equal to 2× Blue warm latency, complete/relevant response content verified in CloudWatch, and sufficient Green sample count.
- 2-1 Green change: Enabled publish = true on aws_lambda_function.chat, added aws_lambda_alias.live with stable_version and canary_weight variables, added chat_lambda_latest_version output, and updated API Gateway integration (uri = aws_lambda_alias.live.invoke_arn) and permission (qualifier = aws_lambda_alias.live.name) so Version 1 (Nova Lite) and Version 2 (Nova Micro) could be routed via live.
- 2-1 final plan lines for alias, canary, switch and rollback: Initial alias setup (day7.tfplan) was Plan: 3 to add, 3 to change, 2 to destroy. (creating aws_lambda_alias.live, updating aws_lambda_function.chat, aws_api_gateway_integration.chat_post, and aws_api_gateway_stage.prod, and replacing aws_api_gateway_deployment.chatbot and aws_lambda_permission.api_gateway); manual drift reconciliation after CLI alias update was Plan: 0 to add, 1 to change, 0 to destroy. (function_version = "2" -> "1" on aws_lambda_alias.live); separate canary/switch plan lines were not retained.
- 2-1 canary counts by version and observed differences: Across 30 direct live alias invocations during the 10% canary (stable_version = "1", canary_weight = 0.1, Green using us.amazon.nova-micro-v1:0), 26 executed Version 1 (us.amazon.nova-lite-v1:0, ~86.7%) and 4 executed Version 2 (us.amazon.nova-micro-v1:0, ~13.3%), consistent with probabilistic ~10% routing; CloudWatch confirmed both versions and models.
- 2-1 switch or rollback decision and reason: Promoted Green (Version 2) to 100% (stable_version = "2", canary_weight = 0) after verifying canary behavior (30/30 invocations executed Version 2), and later reconciled/restored Version 1 (stable_version = "1", canary_weight = 0) with 30/30 invocations logged on us.amazon.nova-lite-v1:0.
- 2-1 rollback time: [Not measured in terminal logs]
- 2-1 drift after changing the alias outside Terraform and how you reconciled it: Running aws lambda update-alias --function-name "${FN}" --name live --function-version 2 changed the alias out-of-band; Terraform subsequently planned function_version = "2" -> "1" because coalesce(var.stable_version, aws_lambda_function.chat.version) evaluated to "1" while stable_version = "1" and canary_weight = 0. Reconciled by aligning configuration with the intended alias target and confirming via aws lambda get-alias.
- 2-2 AI used and prompt: Local coding agent with strict approval gates before applying plans or switching/rolling back, -auto-approve disabled, no terraform destroy/state/force-unlock/AWS settings edits, redaction of account IDs/emails/tokens, model_id = "us.amazon.nova-lite-v1:0", stable_version = "1", canary_weight = 0.1, and maxTokens = 32 as the sole Green code change.
- 2-2 deployment report and decision: Agent preserved uncommitted local alias files, switched model_id from Nova Micro to us.amazon.nova-lite-v1:0 after confirmation, set maxTokens = 32, validated Python/Terraform (leaving pre-existing lambda.tf formatting untouched), refreshed AWS credentials, and fixed the -chdir working directory. Approved .terraform/green.tfplan (Plan: 0 to add, 2 to change, 0 to destroy on aws_lambda_function.chat and aws_lambda_alias.live) after confirming Version 1 used Nova Lite.
- 2-2 canary report and decision: Applied .terraform/green.tfplan (0 added, 2 changed, 0 destroyed), publishing Version 3 at 10% canary behind Version 1. Across 40 test calls on the three-sentence database-index prompt: Blue Version 1 had 34 calls (0 errors, 33 warm samples, median warm latency 830.69 ms), while Green Version 3 had 6 calls (0 errors, 5 warm samples, median warm latency 604.90 ms, 0.73x Blue), plus two handled Bedrock AccessDenied fallback events with no failed invocations. Rejected Green promotion because 6/6 Green responses returned stopReason = max_tokens and ended truncated mid-sentence.
- 2-2 switch report and decision: Did not switch to Green; set canary_weight = 0 without modifying Lambda code, approved and applied .terraform/rollback.tfplan (Plan: 0 to add, 1 to change, 0 to destroy on aws_lambda_alias.live), and verified via aws lambda get-alias that live pointed to Version 1 with no RoutingConfig, followed by 10/10 test invocations hitting Version 1 with 0 errors and complete responses (stopReason = end_turn).
- 2-2 AI mistakes or rule violations and differences from 2-1: Zero rule violations; agent paused on missing AWS credentials, corrected running terraform plan from repo root instead of simplechat/terraform, left unrelated lambda.tf formatting untouched, and resolved CloudWatch log correlation by grouping events by logStreamName. Unlike manual 2-1 (which promoted Version 2), 2-2 used agent-driven plans/gates and rejected Version 3 due to maxTokens = 32 truncation

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date): done — 2026-12-01
- Final `terraform destroy` line: Destroy complete! Resources: 37 destroyed.
- Final state bucket deletion line (redact the account ID): Deleted bucket simplechat-tfstate-<REDACTED>-us-east-1.
