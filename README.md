<p align="center"><img src="assets/banner.svg" alt="IAM Users & Least Privilege" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | free |
| **You need** | An AWS account where you are an administrator, and a private/incognito browser window |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** everybody in a small startup logs in to AWS with one shared password. You give the new intern, Sam, a personal login with exactly the rights Sam needs, then you log in as Sam and try to do more, to prove the rules hold.

| You start with | You finish with |
|----------------|-----------------|
| an AWS account where people share one login | a developers group with a least-privilege policy, Sam's own user tested from Sam's side, a leaked key handled, and Sam's actions found in the audit log |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=d60926d5" width="300" alt="A policy with Action star and Resource star lets a leaked key delete, start and read everything; the narrowed policy allows only reading the receipts bucket"></p>

An investors' security consultant found it three days before the deal: everyone shares one AWS password, written on a sticky note (Exhibit A). Fix identity by Friday, or the deal pauses. And Sam, the new intern, starts today. The CTO: *"Give Sam access to what Sam needs. Not a click more."* Later you meet Exhibit B, a leaked access key.

> [!IMPORTANT]
> **Your mission**
> - Check how healthy the account's identity setup is today
> - Build a group and a **least-privilege** policy for developers
> - Create Sam's user and prove the policy works from Sam's point of view, not just on paper
> - Handle a leaked access key
> - Find the evidence of everything Sam did in the audit log

**Time:** 75-90 min | **Cost:** free (S3 buckets and IAM cost nothing while empty) | **You need:** an AWS account where you are an administrator, and a second browser window (private/incognito)

> Check the **Region** shown at the top right of the console. IAM is global, but the S3 buckets you create will live in the Region you pick. Use the same Region for the whole week.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **IAM** | the part of AWS that decides **who** you are and **what** you may do |
| **user / group** | a user is one person (or program); a group is a set of users that share the same rights |
| **policy** | a JSON document that lists what is allowed (or denied): an `Effect`, some `Action`s (what) and some `Resource`s (on which things) |
| **managed / inline policy** | a **managed** policy is a standalone, named policy you create once and attach to many users, groups or roles. An **inline** policy is written inside one user, group or role and disappears with it |
| **least privilege** | give exactly the rights a job needs, and nothing more |
| **ARN** | the unique name of an AWS thing, for example `arn:aws:s3:::my-bucket` for a bucket and `arn:aws:s3:::my-bucket/*` for the files inside it |
| **root user** | the all-powerful login of the account itself: never used for daily work |
| **MFA** | a second proof of identity (a code on your phone) on top of the password |
| **access key** | a long-lived "password for programs" (an ID and a secret). Convenient, and dangerous if leaked |
| **CloudTrail** | AWS's audit log: who did what, when, from where |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: how bad is the scene?

<p align="center"><img src="assets/gifs/recon.gif?v=0ece01cd" width="640" alt="Terminal: nothing exists yet, so Sam, the Clippy-Developers group and the clippy buckets are all missing"></p>

Before changing anything, look at the account like an auditor would.

1. Open the **IAM** service. In the **left-hand menu** click **Dashboard** (the first entry, above Access management). On that page, find the **Security recommendations** card.
2. Open **Users** and **User groups**. How many exist? The whole course shares this one account, so you will see your classmates' users too. Find yours (the user you signed in with). Which identities here belong to people, and which to machines?
3. Note the **Account ID** (top right, under your name). Write it down, you will need it.
4. Find the **sign-in URL for IAM users** in the **AWS Account** card, on the **right-hand side** of that same Dashboard page (top right, next to the Security recommendations; the card also shows the Account ID and the account alias). The line is called **Sign-in URL for IAM users in this account**. It uses the account alias, or the 12-digit ID if there is none. **Do not create or change the alias**: an account has only one, and it belongs to everybody. Copy the URL, you need it in Part 3.
5. **Your handle.** Everyone shares this account, so every name you create in this lab carries a short **handle** (your IAM user name, lowercase, up to 14 characters). In a terminal (or AWS CloudShell, after cloning your fork) run `bash .lab/handle.sh` and write the result down. Wherever this page says `<handle>`, use it, and never touch something that carries someone else's.

> [!NOTE]
> **Think**
> - What does the dashboard say about **MFA on the root user** and **root access keys**? Why do these two checks matter more than any other?
> - If you are logged in as an IAM user or SSO role today, why is that already better than using the root user for daily work?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Build: a group, a policy, two buckets

### 2.1 Create something to protect

IAM only matters if there is something worth protecting. Create two S3 buckets (**S3 -> Create bucket**, leave defaults, note **Block all public access** stays on):

| Bucket | Purpose |
|--------|---------|
| `clippy-uploads-<handle>-<4 digits>` | The bucket developers are allowed to use |
| `clippy-finance-<handle>-<4 digits>` | Private finance exports, developers must NOT touch these |

Tag each bucket `student = <handle>`. Upload any small file to each.

> [!TIP]
> **Tip**
> The 4 digits can be anything you like, for example `0042`. They exist only because S3 bucket names are **global**: no two buckets in the whole world can share a name, so if `clippy-uploads-<handle>` were already taken by somebody else, AWS would refuse yours. Use the same digits for both buckets, and write them down.

### 2.2 The developer group

Create the user group `Clippy-Developers-<handle>` (IAM -> User groups). Do not attach anything yet.

### 2.3 The policy: what does a Clippy developer need?

Developers need exactly this, and nothing else:

| Need | Details |
|------|---------|
| See servers | List and describe EC2 resources (read-only) |
| Use the uploads bucket | List the bucket; get, put and delete objects in it. **Only that bucket** |
| Read app secrets | Get and describe secrets whose name starts with `clippy/` |
| Write logs and metrics | Basic CloudWatch Logs and `PutMetricData` |

Create the policy **`ClippyDeveloperPolicy-<handle>`** (tag it `student = <handle>`) (IAM -> Policies -> Create policy):

1. Start in the **Visual** editor. For each row of the table add a statement: pick the service, pick actions from the lists (use the access-level groups, such as *List* and *Read*, to find them), and set resources. Notice how the visual editor lets you choose **specific ARNs** instead of `*`.
2. Switch to the **JSON** tab and read what the visual editor generated. Each statement has an `Effect`, `Action` and `Resource`.
3. Look at the validation tabs at the bottom of the JSON editor (**Security**, **Errors**, **Warnings**, **Suggestions**). Read whatever it shows.

> [!NOTE]
> **Predict**
> Edit one statement in the JSON editor so `"Resource"` is `"*"` instead of your bucket ARN, but do not save. What do you expect to change in the validation panel? Look, and write down what happened. Then undo your change.

> [!TIP]
> **Stuck?** Reference policy. Compare it with your own. Differences are fine as long as you can explain them.
>
> **Replace both `clippy-uploads-<handle>-<digits>` with the exact name of the uploads bucket you created**, handle and digits included (for example `clippy-uploads-maria-0042`). If you paste it as it is, the policy points at a bucket that does not exist and Sam will be denied on everything in Part 3. Look at the bucket's real name in the S3 console and copy it.
>
> ```json
> {
>   "Version": "2012-10-17",
>   "Statement": [
>     { "Sid": "SeeServers", "Effect": "Allow", "Action": ["ec2:Describe*"], "Resource": "*" },
>     { "Sid": "OneBucketOnly", "Effect": "Allow",
>       "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
>       "Resource": "arn:aws:s3:::clippy-uploads-<handle>-<digits>" },
>     { "Sid": "ObjectsInThatBucket", "Effect": "Allow",
>       "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
>       "Resource": "arn:aws:s3:::clippy-uploads-<handle>-<digits>/*" },
>     { "Sid": "ClippySecretsOnly", "Effect": "Allow",
>       "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
>       "Resource": "arn:aws:secretsmanager:*:*:secret:clippy/*" },
>     { "Sid": "LogsAndMetrics", "Effect": "Allow",
>       "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents", "cloudwatch:PutMetricData"],
>       "Resource": "*" }
>   ]
> }
> ```

Save the policy, then attach it to the group (**User groups ->** `Clippy-Developers-<handle>` **-> Permissions -> Add permissions**).

### 2.4 Meet Sam

Create the user `sam-intern-<handle>` (IAM -> Users -> Create user):

- Tick **Provide user access to the AWS Management Console** -> **I want to create an IAM user**
- Choose a custom password and untick *Users must create a new password at next sign-in* (to save you time in this lab)
- On the permissions step choose **Add user to group** -> `Clippy-Developers-<handle>`
- Add the tags `Project=clippy`, `Owner=<you>` and `student=<handle>`

> [!TIP]
> **Checkpoint:** open **Users ->** `sam-intern-<handle>` **-> Permissions**. You should see the policy coming from the **group**, not attached directly. Why is that the recommended pattern?

> [!NOTE]
> **Think**
> The console gives you two other ways to give Sam the same rights: **Add permissions -> Attach policies directly** (the managed policy goes straight onto Sam) and **Add permissions -> Create inline policy** (a policy written inside Sam, usable by nobody else). Both work, so do **not** do them here. What happens when you hire ten more interns, or when Sam moves to another team? Which of the three ways would you rather audit, and why?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Prove it: become Sam

<p align="center"><img src="assets/gifs/verify.gif?v=7b5dcb08" width="640" alt="Terminal: Sam&#x27;s seven experiments run from the CLI: servers and the uploads bucket are allowed; launching a server, listing all buckets, the finance bucket and IAM are denied with the exact missing action"></p>

A policy that looks right on paper can still be wrong. Test it for real.

1. Open a **private/incognito window**. Go to the **sign-in URL** you copied in Part 1. Choose **IAM user** and sign in as `sam-intern-<handle>`.
2. Run the experiments below. For each one, **predict first** (allowed or denied?), then try. Record the result in a table: *action - prediction - result*.

| # | Try this as Sam |
|---|-----------------|
| 1 | Open **EC2 -> Instances** |
| 2 | Click **Launch instances** and try to launch any instance |
| 3 | Open S3 in the console. What does the bucket list page say? |
| 4 | Open your **uploads** bucket directly by pasting this URL (use your bucket name and Region): `https://s3.console.aws.amazon.com/s3/buckets/clippy-uploads-<handle>-<digits>` |
| 5 | Upload a new file to the uploads bucket, then download it |
| 6 | Try to open the **finance** bucket the same way |
| 7 | Open **IAM -> Users** |

<details>
<summary>Show what you should find</summary>

Roughly: **1** works (you can list servers, read-only); **2** is denied; **3** says you cannot list buckets; **4** opens the uploads bucket; **5** works; **6** is denied; **7** is denied. In 4 some side panels of the S3 page may also show small "permission" notices: that is expected, because the console asks for more than the policy gives, and it is a good sign that least privilege is working. If an experiment differs from this, compare your policy with the reference one before you assume the console is wrong.

</details>

> [!WARNING]
> **Break it**
> Read the full red error text in experiment 2 and in experiment 6. They tell you exactly **who** was denied, **which action**, on **which resource** and **why**. Find the sentence that says which kind of policy was missing.

> [!NOTE]
> **Think**
> - Experiment 3: why can Sam use the uploads bucket but not even *list* all buckets? What single action would you have to add to fix the bucket list, and what would that leak?
> - Does making the console "feel nice" ever conflict with least privilege? Where would you draw the line?

Stay signed in as Sam in this window for Part 5.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Exhibit B: the leaked key

Back in your **admin** window. At 14:05 your phone buzzes: *"GitHub Secret Scanning: an AWS access key was found in a public repository."* Sam pushed `.env` to GitHub.

1. Go to **Users ->** `sam-intern-<handle>` **-> Security credentials -> Access keys -> Create access key**. Pick **Command Line Interface (CLI)**. Read the **alternatives** AWS recommends instead of long-lived keys, and write down two of them. Create the key (you do not need to save the secret).
2. Look at the **Last used** column for the key. What does it say, and what would it show if the key had been abused?
3. Respond like an incident handler: **Deactivate** the key first (do not delete yet). Why deactivate before delete? What can you still do with a deactivated key that you cannot do with a deleted one?
4. Open **Users ->** `sam-intern-<handle>` **-> Last accessed** (the Access Advisor tab). Which services has Sam actually used? What would you do with this list when tightening a policy?
5. Delete the key.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Exhibit C: what did Sam do?

The investors will ask: *"Can you prove who did what?"* The answer lives in **CloudTrail**.

1. Open **CloudTrail -> Event history**. Set the lookup attribute to **User name** and the value to `sam-intern-<handle>`.
2. Find these events and open each one to read the JSON record:
   - `ConsoleLogin`
   - the denied `RunInstances`: look for the `errorCode` and `errorMessage` fields
   - Your own `CreateUser` and `CreateAccessKey` events: find the field that says **who** did it and **from which IP**
3. Copy the `eventName`, `errorCode`, `errorMessage` and `userIdentity.userName` of the denied `RunInstances` event for your submission.

> Events can take **5-15 minutes** to appear. If the list is empty, carry on with the next section and come back. Event history shows one Region at a time (top right): if the `ConsoleLogin` is missing, switch the Region to **US East (N. Virginia)** and look again, because console sign-ins are often recorded there.

> [!NOTE]
> **Think** CloudTrail Event history only keeps 90 days and only management events. What would you configure to keep logs for a year, and where should they be stored so even an administrator cannot quietly delete them?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=2fe64121" width="640" alt="Terminal: after the console clean-up, teardown-check.sh prints TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. In the console, delete in this order: **the user** `sam-intern-<handle>` (access keys first), **the group** `Clippy-Developers-<handle>`, **the policy** `ClippyDeveloperPolicy-<handle>`, then **empty and delete** both of your S3 buckets. Do not touch the account alias or anything with another handle.
2. Run the check with your **admin** credentials (not Sam's), in a terminal with the AWS CLI or in AWS CloudShell.

Then run the proof:

```bash
./teardown-check.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Questions to answer**

1. Paste your 7-row table from the "become Sam" part: action, your prediction, what actually happened.
2. Paste the full AccessDenied error Sam got when launching an instance. Which part tells you *why* the action was denied? Rewrite it in your own words.
3. You found Sam's leaked key at 14:05. List, in order, the first four things you would do and explain why you deactivate before you delete.
4. **Tear down.** Paste the output of `./teardown-check.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
