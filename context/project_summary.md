Project: ClientOps Lite

Goal:
Build a lightweight CRM for managing leads, opportunities, and delivery projects.

Core objects:
- Standard: Lead, Account, Contact, Opportunity, Task
- Custom: Project__c, Interaction__c

Key logic:
- Closed Won Opportunity creates a Project__c
- Interaction__c logs client touchpoints
- High priority interactions create follow-up tasks
- Projects track delivery status and deadlines

Technical approach:
- Salesforce DX source format
- Use Flows over Apex whenever possible
- Keep implementation simple and modular

Important:
This is an MVP. Avoid overengineering.