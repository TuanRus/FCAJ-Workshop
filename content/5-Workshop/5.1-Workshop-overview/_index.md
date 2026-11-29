---
title : "Introduction"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 5.1. </b> "
---

TODO: write content

#### Before you start: open AWS Support cases

{{% notice warning %}}
**Bedrock tokens.** 
New AWS accounts start with a Bedrock quota of **0** requests and **0** tokens per minute for every model, so AI meter reading fails with `ThrottlingException: Too many tokens per day`. Approval can take from a few hours to a few days, so open the request **before** you start the workshop:

1. Open **AWS Support Center → Create case → Service limit increase**.
2. Choose service **Amazon Bedrock**, region **Asia Pacific (Sydney) ap-southeast-2**.
3. Request **Cross-region model inference requests per minute for Anthropic Claude Haiku 4.5** (`L-CCA5DF70`) and **Cross-region model inference tokens per minute for Anthropic Claude Haiku 4.5** (`L-58BE175A`), and explain the use case (reading electricity and water meter photos for a boarding-house management app).

**Amazon SES production access.** New accounts are in the **SES sandbox**: they can only send email to addresses that have been verified in SES. To send notification emails to any tenant or landlord, open **Amazon SES console → Account dashboard → Request production access** (this opens an AWS Support case), choose region **ap-southeast-2**, mail type **Transactional**, and describe how RoomLedger sends emails (meter reading and invoice notifications to users who signed up).
{{% /notice %}}
