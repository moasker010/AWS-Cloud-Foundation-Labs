# Lab 1 — Introduction to AWS IAM

> **AWS Cloud Foundation | Hands-on Lab**

## 📌 Overview



The lab uses **IAM Users, Groups, and Policies** to control access to:

- **Amazon S3**
- **Amazon EC2**

Access was then **tested and validated** using authorized and unauthorized operations.

---

## 🎯 Objectives

- Configure IAM Users and Groups.
- Assign permissions using IAM Policies.
- Apply the **Principle of Least Privilege**.
- Validate allowed and denied access.

---

## ☁️ Services

`AWS IAM` · `Amazon EC2` · `Amazon S3`

---

## 🔐 Access Model

![IAM Users](Images/11-access-validation-summary.png)

## ⚙️ IAM Configuration

### IAM Users

The lab uses three IAM Users:

- `user-1`
- `user-2`
- `user-3`

![IAM Users](Images/01-iam-users.png)

*IAM Users configured for the lab.*

---

### IAM Groups

Three IAM Groups were used to organize permissions based on user responsibilities:

- `S3-Support`
- `EC2-Support`
- `EC2-Admin`

![IAM Groups](Images/02-iam-groups.png)

*IAM Groups used to implement the access model.*

---

### User-to-Group Assignment

Each user was assigned to the group corresponding to their required access level:

| User | Group | Access |
|---|---|---|
| `user-1` | `S3-Support` | S3 Read-Only |
| `user-2` | `EC2-Support` | EC2 Read-Only |
| `user-3` | `EC2-Admin` | EC2 View / Start / Stop |



## 🔐 IAM Policies

IAM Policies define the permissions assigned to each IAM Group.  
Each group provides a different level of access according to the user's job function.

---

### `S3-Support`

**Purpose:** Read-only access to Amazon S3.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:Get*",
        "s3:List*",
        "s3:Describe*",
        "s3-object-lambda:Get*",
        "s3-object-lambda:List*"
      ],
      "Resource": "*"
    }
  ]
}
```

### `EC2-Support` Policy

Provides read-only access to Amazon EC2 and related AWS services.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:Describe*",
                "ec2:GetSecurityGroupsForVpc"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "elasticloadbalancing:Describe*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "cloudwatch:ListMetrics",
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:Describe*"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "autoscaling:Describe*",
            "Resource": "*"
        }
    ]
}
```
### `EC2-Admin` Policy

Provides administrative access to Amazon EC2 as required by the lab.

**Expected permissions:**

- View EC2 instances
- Start EC2 instances
- Stop EC2 instances

## 🔎 Access Verification

The configured IAM permissions were validated by testing each user against authorized and unauthorized AWS operations.

### `user-1` — S3 Support

`user-1` is assigned to the `S3-Support` group and should have read-only access to Amazon S3.

#### S3 Access — Allowed

![user-1 S3 Access](Images/04-user-1-s3-allowed.png)

`user-1` successfully accessed Amazon S3 using the permissions inherited from the `S3-Support` group.

#### EC2 Access — Denied

![user-1 EC2 Access](Images/05-user-1-ec2-denied.png)

`user-1` was denied access to Amazon EC2 because the assigned policy does not provide the required EC2 permissions.
---

### `user-2` — EC2 Support

`user-2` is assigned to the `EC2-Support` group and should have read-only access to Amazon EC2.

#### EC2 Access — Allowed

![user-2 EC2 Access](Images/06-user-2-ec2-allowed.png)

`user-2` successfully viewed the EC2 instance using the permissions inherited from the `EC2-Support` group.

#### EC2 Stop — Denied

![user-2 EC2 Stop](Images/07-user-2-ec2-stop-denied.png)

`user-2` was denied permission to stop the EC2 instance because the assigned policy provides read-only access.

#### S3 Access — Denied

![user-2 S3 Access](Images/08-user-2-s3-denied.png)

`user-2` was denied access to Amazon S3 because the assigned permissions are limited to EC2 and related services.
---
### `user-3` — EC2 Admin

`user-3` is assigned to the `EC2-Admin` group and is granted the elevated EC2 permissions required by the lab.

#### EC2 Access — Allowed

![user-3 EC2 Access](Images/09-user-3-ec2-allowed.png)

`user-3` successfully accessed the EC2 instance with the permissions inherited from the `EC2-Admin` group.

#### EC2 Stop — Allowed

![user-3 EC2 Stop](Images/10-user-3-ec2-stop-allowed.png)

`user-3` successfully performed the **Stop Instance** operation, confirming that the required administrative permission was applied correctly.

## 📊 Validation Results

The IAM configuration was successfully validated through a combination of allowed and denied access tests.

| User | S3 | EC2 View | EC2 Stop |
|---|:---:|:---:|:---:|
| `user-1` | ✅ | ❌ | ❌ |
| `user-2` | ❌ | ✅ | ❌ |
| `user-3` | ❌ | ✅ | ✅ |

The results confirm that each user received the intended level of access based on their assigned IAM Group and Policies.

---

## 💡 Key Takeaways

- **IAM Groups** simplify permission management by organizing users according to their responsibilities.
- **IAM Policies** define the specific AWS actions that users are allowed to perform.
- **Least Privilege** limits access to only what each role requires.
- **Access testing** verifies that both authorized and unauthorized operations are correctly enforced.

---

## 🏁 Lab Outcome

Successfully implemented and validated a role-based **AWS IAM access-control model** using IAM Users, Groups, and Policies across **Amazon S3** and **Amazon EC2**.

The lab demonstrated how IAM can enforce different permission levels while preventing unauthorized access.