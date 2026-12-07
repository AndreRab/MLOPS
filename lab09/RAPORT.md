## Configuration
```
manoftheprincess@Andreis-MacBook-Air lab09 % aws sts get-caller-identity                                             

{
    "UserId": "AROA6GBMAT4GR32KVCHUW:user5773881=435136@student.agh.edu.pl",
    "Account": "975049891597",
    "Arn": "arn:aws:sts::975049891597:assumed-role/voclabs/user5773881=435136@student.agh.edu.pl"
}
manoftheprincess@Andreis-MacBook-Air lab09 % 
manoftheprincess@Andreis-MacBook-Air lab09 % export AWS_REGION=us-east-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

## Build the index
```
manoftheprincess@Andreis-MacBook-Air lab09 % uv run python app/prepare_index.py
Selected 76661 papers in 28.2 s
Downloading bytes: ███Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.          
Fetching 4 files: 100%|███████████████████████████████| 4/4 [00:05<00:00,  1.43s/it]
Reconstruction complete: 100%|█████████████████████████| 31.4MB / 31.4MB, 6.76MB/s  
Download complete: █████████████████████████████████████████████| 29.8MB, 9.22MB/s  
100%|███████████████████████████████████████████████| 75/75 [00:04<00:00, 15.76it/s]
Embedded them into 256 dimensions in 11.3 s█████████| 75/75 [00:04<00:00, 15.77it/s]

76661 papers published 2025-01 .. 2026-10, 75.2 MB in /Users/manoftheprincess/Helloworld/Uni/agh/sem2/MLOps_course_AGH/lab09/app/data/index.parquet
  cs.AI: 41669
  cs.LG: 40381
  cs.CL: 19758
```

## Local running

```
(mlops-course-agh-lab-09) manoftheprincess@Andreis-MacBook-Air lab09 % curl "http://localhost:8000/search?q=speculative+decoding&k=3"
curl "http://localhost:8000/search?q=evaluating+retrieval+augmented+generation&category=cs.CL&since=2026-01"
curl "http://localhost:8000/version"

{"took_ms":37.51,"results":[{"id":"2610.08678","title":"Secure Speculative Decoding for Large Language Models","url":"https://arxiv.org/abs/2610.08678","published":"2026-10","categories":"cs.CR cs.AI cs.LG","score":0.6472},{"id":"2602.13836","title":"Speculative Decoding with a Speculative Vocabulary","url":"https://arxiv.org/abs/2602.13836","published":"2026-02","categories":"cs.CL","score":0.6292},{"id":"2608.08721","title":"LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization","url":"https://arxiv.org/abs/2608.08721","published":"2026-08","categories":"cs.CL cs.AI","score":0.5821}]}{"took_ms":15.02,"results":[{"id":"2604.07985","title":"Predicting the Benefit of Retrieval Augmentation in Open-Domain Question Answering","url":"https://arxiv.org/abs/2604.07985","published":"2026-04","categories":"cs.CL cs.IR","score":0.6633},{"id":"2607.01852","title":"Evaluating Chunking Strategies for Retrieval-Augmented Generation on Academic Texts","url":"https://arxiv.org/abs/2607.01852","published":"2026-07","categories":"cs.IR cs.AI cs.CL","score":0.6524},{"id":"2607.29402","title":"Bridging the Question-Answer Gap in Retrieval-Augmented Generation: Hypothetical Prompt Embeddings","url":"https://arxiv.org/abs/2607.29402","published":"2026-07","categories":"cs.IR cs.CL","score":0.6044},{"id":"2610.31606","title":"How Ground Truth Shapes Retrieval Scores: Evidence-Aware Evaluation of a Retrieval-Augmented Generation System for Breast Lesions","url":"https://arxiv.org/abs/2610.31606","published":"2026-10","categories":"cs.CL cs.AI","score":0.5928},{"id":"2607.06641","title":"Healthier LLMs: Retrieval-Augmented Generation for Public Health Question Answering","url":"https://arxiv.org/abs/2607.06641","published":"2026-07","categories":"cs.CL cs.AI cs.LG","score":0.5892}]}{"version":"dev","model":"minishlab/blink-8M@593ed556","papers":76661,"index_built_at":"2026-12-07T15:01:51Z"}%       
```

## Local running in Docker
```
manoftheprincess@Andreis-MacBook-Air lab09 % curl "http://localhost:8000/search?q=speculative+decoding&k=3"
curl "http://localhost:8000/search?q=evaluating+retrieval+augmented+generation&category=cs.CL&since=2026-01"
curl "http://localhost:8000/version"
{"took_ms":279.73,"results":[{"id":"2610.08678","title":"Secure Speculative Decoding for Large Language Models","url":"https://arxiv.org/abs/2610.08678","published":"2026-10","categories":"cs.CR cs.AI cs.LG","score":0.6472},{"id":"2602.13836","title":"Speculative Decoding with a Speculative Vocabulary","url":"https://arxiv.org/abs/2602.13836","published":"2026-02","categories":"cs.CL","score":0.6292},{"id":"2608.08721","title":"LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization","url":"https://arxiv.org/abs/2608.08721","published":"2026-08","categories":"cs.CL cs.AI","score":0.5821}]}{"took_ms":70.59,"results":[{"id":"2604.07985","title":"Predicting the Benefit of Retrieval Augmentation in Open-Domain Question Answering","url":"https://arxiv.org/abs/2604.07985","published":"2026-04","categories":"cs.CL cs.IR","score":0.6633},{"id":"2607.01852","title":"Evaluating Chunking Strategies for Retrieval-Augmented Generation on Academic Texts","url":"https://arxiv.org/abs/2607.01852","published":"2026-07","categories":"cs.IR cs.AI cs.CL","score":0.6524},{"id":"2607.29402","title":"Bridging the Question-Answer Gap in Retrieval-Augmented Generation: Hypothetical Prompt Embeddings","url":"https://arxiv.org/abs/2607.29402","published":"2026-07","categories":"cs.IR cs.CL","score":0.6044},{"id":"2610.31606","title":"How Ground Truth Shapes Retrieval Scores: Evidence-Aware Evaluation of a Retrieval-Augmented Generation System for Breast Lesions","url":"https://arxiv.org/abs/2610.31606","published":"2026-10","categories":"cs.CL cs.AI","score":0.5928},{"id":"2607.06641","title":"Healthier LLMs: Retrieval-Augmented Generation for Public Health Question Answering","url":"https://arxiv.org/abs/2607.06641","published":"2026-07","categories":"cs.CL cs.AI cs.LG","score":0.5892}]}{"version":"dev","model":"minishlab/blink-8M@593ed556","papers":76661,"index_built_at":"2026-12-07T15:01:51Z"}%       
```

## Task 1 
![ECR ex1](screenshots/ECR1.png)

Using a new tag for each release, such as v1 and v2, makes deployments predictable and traceable. If a deployment only changes configuration, it can still use the same explicitly selected image version instead of unexpectedly pulling a newer image through latest. Versioned tags also make rollback straightforward: redeploy the previous tag, such as v1, if v2 has a problem.

## Task 2

Result JSON:
```json
{
  "taskDefinitionArn": "arn:aws:ecs:us-east-1:975049891597:task-definition/arxiv-search:3",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "975049891597.dkr.ecr.us-east-1.amazonaws.com/arxiv-search@sha256:7f422d4b8db66db5256cb60986bc68f05683fe41e87912263887fbef155dbd3b",
      "cpu": 0,
      "portMappings": [
        {
          "containerPort": 8000,
          "hostPort": 8000,
          "protocol": "tcp",
          "name": "app-8000-tcp",
          "appProtocol": "http"
        }
      ],
      "essential": true,
      "environment": [
        {
          "name": "INDEX_URI",
          "value": "s3://arxiv-search-index-975049891597/index/index.parquet"
        }
      ],
      "environmentFiles": [],
      "mountPoints": [],
      "volumesFrom": [],
      "ulimits": [],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/arxiv-search",
          "awslogs-create-group": "true",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        },
        "secretOptions": []
      },
      "systemControls": []
    }
  ],
  "family": "arxiv-search",
  "taskRoleArn": "arn:aws:iam::975049891597:role/LabRole",
  "executionRoleArn": "arn:aws:iam::975049891597:role/LabRole",
  "networkMode": "awsvpc",
  "revision": 3,
  "volumes": [],
  "status": "ACTIVE",
  "requiresAttributes": [
    {
      "name": "com.amazonaws.ecs.capability.logging-driver.awslogs"
    },
    {
      "name": "ecs.capability.execution-role-awslogs"
    },
    {
      "name": "com.amazonaws.ecs.capability.ecr-auth"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.19"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.21"
    },
    {
      "name": "com.amazonaws.ecs.capability.task-iam-role"
    },
    {
      "name": "ecs.capability.execution-role-ecr-pull"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.18"
    },
    {
      "name": "ecs.capability.task-eni"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.29"
    }
  ],
  "placementConstraints": [],
  "compatibilities": [
    "EC2",
    "FARGATE",
    "MANAGED_INSTANCES"
  ],
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "requiresCompatibilities": [
    "FARGATE"
  ],
  "cpu": "512",
  "memory": "1024",
  "registeredAt": "2026-12-07T16:01:10.405Z",
  "registeredBy": "arn:aws:sts::975049891597:assumed-role/voclabs/user5773881=435136@student.agh.edu.pl",
  "enableFaultInjection": false,
  "tags": []
}
```

ECS uses the task execution role to pull the container image from ECR and send logs to CloudWatch. The application uses the task role to access S3 and download the index. If the task role cannot read the index object, the application receives an AccessDenied error during startup and the task will fail to start properly.

## Task 3

![EX3](screenshots/EX3.png)

Traffic through the NAT Gateway: Tasks in the private subnets use the NAT Gateway for outbound connections to ECR, S3, the Hugging Face Hub, and CloudWatch. The NAT Gateway allows these connections to reach the internet or AWS services without making the tasks directly reachable from the internet.

What prevents someone from reaching a task using its private IP? First, the private subnet has no route that allows inbound connections from the internet. Second, the task’s security group allows TCP port 8000 only from the load balancer’s security group, not from arbitrary sources.

## Task 4

### Target group

![Target group with two healthy registered targets](screenshots/EX4_1.png)

The target group has two registered targets, and both are healthy.

### Search through the load balancer

```
manoftheprincess@Andreis-MacBook-Air lab09 % export ALB=http://arxiv-search-120069623.us-east-1.elb.amazonaws.com                                     
curl "$ALB/search?q=speculative+decoding&k=3"
curl "$ALB/version"
{"took_ms":103.44,"results":[{"id":"2610.08678","title":"Secure Speculative Decoding for Large Language Models","url":"https://arxiv.org/abs/2610.08678","published":"2026-10","categories":"cs.CR cs.AI cs.LG","score":0.6472},{"id":"2602.13836","title":"Speculative Decoding with a Speculative Vocabulary","url":"https://arxiv.org/abs/2602.13836","published":"2026-02","categories":"cs.CL","score":0.6292},{"id":"2608.08721","title":"LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization","url":"https://arxiv.org/abs/2608.08721","published":"2026-08","categories":"cs.CL cs.AI","score":0.5821}]}{"version":"v1","model":"minishlab/blink-8M@593ed556","papers":76661,"index_built_at":"2026-12-07T15:01:51Z"}%   
```

Both requests succeeded through the load balancer: the search endpoint returned three results, and `/version` confirmed that version `v1` was serving the 76,661-paper index.

### Startup time

![CloudWatch startup logs for the two Fargate tasks](screenshots/EX4_6.png)

CloudWatch reported these startup components for the two Fargate tasks:

| Task | Model load (s) | Index load (s) | Sum of measured stages (s) |
|---|---:|---:|---:|
| 1 | 1.00 | 4.42 | 5.42 |
| 2 | 0.84 | 4.37 | 5.21 |
| Average | 0.92 | 4.40 | 5.32 |

The local container reported:

```json
{"event": "startup", "version": "dev", "model_seconds": 3.92, "index_seconds": 1.5, "papers": 76661}
```

Its measured stages sum to 5.42 seconds. This is close to the Fargate average of 5.32 seconds; in this run, the local container took about 0.1 seconds longer. These sums cover model and index loading, not every part of container startup, and small differences can vary between runs.

### Health check grace period

If a task needs 70 seconds to start and the health check grace period is 0, ECS does not get a grace period to ignore failed health checks while the application is starting. The load balancer can mark the task unhealthy before it becomes ready, causing ECS to stop and replace it. The replacement may encounter the same issue, so the service can repeatedly restart tasks and the deployment may fail.

## Task 5

### Load test and scaling prediction

The Locust charts show the initial run with 3 users at roughly 2.5–3 requests/s, followed by a ramp to 20 users. At 20 users, throughput reached about 16–17 requests/s, then settled around 13–14 requests/s. There was a brief interruption around 7:50 PM: throughput fell to zero, with a short failure spike, before recovering. The per-second p95 in Locust was usually a few hundred milliseconds, with transient spikes close to 1,000 ms.

![Locust users, request rate and response-time charts](screenshots/total_requests_per_second_1796669105.079.png)

Each user sends about 0.9 requests/s, so 20 users produce about 18 requests/s. One task handles about 3 requests/s at the 50% CPU target, so the estimate is about 6 tasks to keep CPU near 50%. With the configured maximum of 4, the service cannot reach that estimate; the observed maximum was 4 healthy targets.

### CloudWatch observations

![ECS CPU utilization, healthy targets and ALB target response time](screenshots/EX5_metrics.png)

The one-minute CloudWatch graph uses `Average` for `HealthyHostCount` and `CPUUtilization`, and p95 for `TargetResponseTime`. It shows the healthy count increasing from 2 to 3 and then 4, with CPU peaking at 55.48%. Later, the healthy count falls back through 3 to 2 as load decreases. The service reached the configured maximum of 4 healthy tasks during the high-load interval. The graph's one-minute resolution shows the scale-out in successive samples, but the screenshots do not provide a reliable exact delay from the start of the 20-user ramp to each new task.

During the 20-user interval, the Locust p95 was usually about 300–400 ms, with a transient peak close to 970 ms. The ALB `TargetResponseTime` p95 is approximately 0.25–0.35 s in the graph; this is a visual estimate because it shares an axis with CPU utilization. The Logs Insights output shows app p95 values of 203.0–235.6 ms for the populated high-load minutes from 18:45 to 18:53 UTC, averaging 218.5 ms across those eight one-minute bins. There is no row for 18:49 UTC, which appears to align with the brief Locust interruption after converting the Locust local time to UTC. These are per-window percentiles, not a single pooled p95 for the entire test.

The approximate ordering is Locust p95 >= ALB p95 >= app p95. Locust includes the full client-to-service round trip, `TargetResponseTime` measures the ALB-to-target interval, and `took_ms` measures time inside the search function. Their windows and populations differ, so small deviations from this ordering are possible.

![CloudWatch Logs Insights request counts and per-minute app p95 during the load test](screenshots/EX5_logs_insights.png)

The app p95 values above came from this Logs Insights query, with the time range aligned to the load test:

```text
filter event = "search"
| stats count(*) as requests, pct(took_ms, 95) as p95_ms by bin(1m)
```

The policy's 30-second scale-out cooldown reacts quickly to rising load, while the 120-second scale-in cooldown avoids removing capacity during a short lull. The longer scale-in cooldown reduces oscillation and leaves time to absorb another burst of traffic.

## Cleaning check
```
manoftheprincess@Andreis-MacBook-Air lab09 % aws ecs list-clusters --query "clusterArns"
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName"
aws ec2 describe-nat-gateways --filter Name=state,Values=pending,available --query "NatGateways[].NatGatewayId"
aws ec2 describe-addresses --query "Addresses[].PublicIp"
aws ecr describe-repositories --query "repositories[].repositoryName"
aws s3api list-buckets --query "Buckets[?starts_with(Name, 'arxiv-search')].Name"
aws logs describe-log-groups --log-group-name-prefix /ecs/arxiv-search --query "logGroups[].logGroupName"

[]
[]
[]
[]
[]
[]
[]
```