# Algorithm Lab: Savings Goal Tracking System

## Step 1: Requirements & Variables
- Functionalities: Savings Goal, Savings Progress, Savings Goal Status, Savings Goal Notification
- Variables: User ID, Target Amount, Target Date, Savings Goal, Amount Saved
- Actions: Create, Store, Return, Update, Retrieve, Compose, Send

## Step 2: Pseudocode
START
INPUT User_ID, Savings_Goal, Target_Amount, Target_Date
SET Amount_Saved = 0
STORE goal record

INPUT Deposit_Amount, Current_Date
RETRIEVE goal record
UPDATE Amount_Saved = Amount_Saved + Deposit_Amount

IF Amount_Saved >= Target_Amount THEN
    SET Status = "Completed"
ELSE IF Current_Date > Target_Date THEN
    SET Status = "Expired / Unmet"
ELSE
    SET Status = "In Progress"
END IF

IF Amount_Saved < Target_Amount AND (Target_Date - Current_Date) <= 7 THEN
    COMPOSE reminder notification
    SEND notification to user
END IF

RETURN Status
END

## Step 3: Flowchart
![Flowchart](flowchart.jpeg)
