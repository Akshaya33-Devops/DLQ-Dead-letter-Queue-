Dead Letter Queue (DLQ)

🎯 Purpose

This project is used to handle failed messages in AWS SQS.
If a message cannot be processed after multiple tries, it is moved to a backup queue called Dead Letter Queue (DLQ).

🧠 What I learned

Create SQS main queue
Create Dead Letter Queue
Attach DLQ to main queue
Understand message retry system

🪜 Steps

1️⃣ Create DLQ
Go to AWS Console
Search SQS
Click Create queue
Name: my-dlq
Click Create

2️⃣ Create Main Queue
Click Create queue again
Name: my-main-queue
Click Create

3️⃣ Attach DLQ
Open my-main-queue
Click Edit
Enable Dead Letter Queue (DLQ)
Select my-dlq
Set Max receive count = 3
Click Save

4️⃣ Test DLQ
Send message to main queue
Poll message (do NOT delete it)
AWS retries message 3 times
After failure, message moves to DLQ
📌 Result

Failed messages are automatically moved from main queue to DLQ after retry limit.