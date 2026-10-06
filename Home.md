#Azure Data Engineering End-To-End Project based on Medallion Architecture

**##*Project Explanation:-***
I was working for a retail company like a supermarket chain with multiple stores.

***Step1: Business Scenario***

We have multiple supermarket stores.
Each stores generates:
   Sales data-->Stored in SQL Server,
   Marketing data --> Stored in MySQL,
   Customer behavior -->Coming from Web API

***Step2:- Problem statement***
Data is scattered everywhere. Company cannot make decisions easily.
Problems:-
Data is in different systems
No central place
No reporting
No real-time insights

***Step3:- Solution Overview***
I have build a centralized data platform on Azure

**Source Systems:-**
1.SQL Server(On-Prem)-Sales data
Tables:- Categories,products,customers,stores,Sales_Transactions

2.MySQL(On-Prem)-Marketing data
Tables:-Campaigns,Customer_segments,promotions,Customer_Campaign_Map

3.Web API- User behavior data
Tables:- Products,carts,users 

**Control& Monitoring layer:-**
Azure SQL Database
-control_watermark Table(Incremental load)
-audit_log_table(pipeline tracking)

Stored_procedures

sp_update_watermark
sp_pipeline_audit_start

Security:-
Azure key vault
Stores secrets(DB passwords,API keys)
secure access from ADF & databricks


<img width="1047" height="606" alt="control_water" src="https://github.com/user-attachments/assets/d1fe7138-5dc6-4150-8d8e-7e5465240e81" />

<img width="405" height="620" alt="image" src="https://github.com/user-attachments/assets/51f51600-3778-4461-beef-0e3f3fe25cfd" />

End to End Flow:-

<img width="1000" height="558" alt="image" src="https://github.com/user-attachments/assets/ac7c4311-0d50-4b9b-a5df-604afa50ac63" />
