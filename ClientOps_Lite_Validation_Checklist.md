# ClientOps Lite — Validation Checklist

## Purpose
Validate that data model, automations, and UI work end-to-end in realistic scenarios.

---

## 1. Data Model Validation

### Project__c
- [ ] Record can be created manually
- [ ] All fields are visible (FLS correctly configured)
- [ ] Picklists work:
  - [ ] Project_Status__c
  - [ ] Project_Type__c

### Interaction__c
- [ ] Interaction can be created
- [ ] Project__c is required (Master-Detail)
- [ ] Interaction_Date__c accepts DateTime
- [ ] Priority__c and Type__c work correctly

---

## 2. Automation Validation

### 2.1 Opportunity → Project

**Scenario**
- Set Opportunity Stage = Closed Won

**Expected**
- [ ] Project is automatically created
- [ ] Project.Name = Opportunity Name + " Project"
- [ ] Opportunity__c populated
- [ ] Account__c populated
- [ ] Project_Status__c = Planned
- [ ] Project_Type__c populated
- [ ] Project_Start_Date__c = Today

---

### 2.2 Interaction → Task

**Scenario**
Create Interaction with:
- Priority = High
- Follow_Up_Required = true

**Expected**
- [ ] Task is created
- [ ] Task.Subject = Follow up
- [ ] Task.ActivityDate = Follow_Up_Date__c
- [ ] Task.WhatId = Project
- [ ] Task.Priority = High
- [ ] Task.Status = Not Started
- [ ] Task.Description = Summary

---

### 2.3 Interaction → Update Project

**Scenario 1**
- Create Interaction with today’s date

**Expected**
- [ ] Project.Last_Client_Interaction_Date__c updated

**Scenario 2**
- Create Interaction with older date

**Expected**
- [ ] Project is NOT updated

**Scenario 3**
- Create Interaction with newer date

**Expected**
- [ ] Project is updated with new date

---

### 2.4 Project Overdue Logic (Before Save)

**Scenario 1**
- Target_End_Date = past date
- Status = Active

**Expected**
- [ ] Overdue__c = true

**Scenario 2**
- Target_End_Date = past date
- Status = Completed

**Expected**
- [ ] Overdue__c = false

**Scenario 3**
- Target_End_Date = future date

**Expected**
- [ ] Overdue__c = false

---

## 3. UI / UX Validation

### App Navigation
- [ ] "ClientOps Lite" app is visible
- [ ] Tabs available:
  - [ ] Projects
  - [ ] Interactions
  - [ ] Opportunities
  - [ ] Accounts
  - [ ] Contacts
  - [ ] Tasks

### Project Record Page
- [ ] Highlights Panel visible
- [ ] Record Details visible
- [ ] Related List: Interactions
- [ ] Related List: Tasks

### Interaction Record Page
- [ ] Highlights Panel visible
- [ ] Record Details visible
- [ ] Project relationship visible

---

## 4. Security Validation

### Permission Set
- [ ] Access to Project__c (Create, Read, Edit)
- [ ] Access to Interaction__c
- [ ] Access to Task
- [ ] Field-level security configured

---

## 5. End-to-End Scenario

**Full flow**

1. Create Account
2. Create Opportunity
3. Set Stage = Closed Won

Expected:
- [ ] Project created automatically

4. Open Project
5. Create Interaction (High + Follow Up)

Expected:
- [ ] Task created
- [ ] Project updated

6. Update Project:
- Set Target_End_Date to past date

Expected:
- [ ] Overdue__c = true

---

## 6. Additional Checks

- [ ] No flow errors
- [ ] No infinite loops
- [ ] All flows are active


---

## 7. Aggiungi tutto a Git

```bash
git add .