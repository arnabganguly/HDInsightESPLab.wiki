Enabling ranger policies in HDInsight using ESP can be an involved process and hence there was a necessity to succinctly document the steps. 

HDInsight uses Azure Active Directory domain services and ESP to create and administer Ranger and hence there is a need for us to create AAD-DS and related resources before we can begin with enabling ESP in HDInsight. Only portal-based creation is discussed in this blog, but the same can be automated through ARM scripts. The names and regions used in this blog are not mandatory and can be chosen as per the customer requirements. 

What you need?
a. An Azure subscription with Owner access on the Azure Active directory. You could use the Azure Trial Version or MSDN Credits to get one. 

Enable Azure Active Directory Domain Services ( AAD – DS) 

This involves 4 steps 
1.	Configure basic settings 
2.	Configure Network settings 
3.	Configure Group Membership 
4.	Enable AD Domain Services
5.	Join a Windows VM to manage the domain ( Optional ) 
6.	Configure Secure LDAP for an AAD-DS managed domain
7.	Create an authorize a managed identity 
8.	Create various HDInsight clusters with ESP 
9.	Discussion on Ranger policies in Hive , Hbase , Spark and Kafka. 

Configure Basic Settings 
  
1.	Log into your Azure Subscription and create a resource group(aghdirangerdemo) to hold the assets

