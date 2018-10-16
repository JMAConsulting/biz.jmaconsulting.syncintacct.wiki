# Sage Intacct Integration Extension

This extension offers integration between CiviCRM and Sage Intacct. It allows staff to submit contribution entries and grant financial entries as G/L (General Ledger) and A/P (Account Payable) entries respectively, to Sage Intacct.

## Requirements

After installing extension, you need to provide Sage Intacct company credentials at CiviCRM >> Administer >> System Settings >> CiviCRM Sage Intact Integration
![Screenshot](https://user-images.githubusercontent.com/3735621/47014230-44265680-d167-11e8-92a3-c68adc833a25.png)

For further details please check [here](https://developer.intacct.com/web-services/#requirements) These company credentials are later used for web-service authentication to interact with Intacct sandbox. 

## Usage

### Sync Contribution transactions to Intacct as G/L entries

This extension post G/L entries to Intacct as one of the Financial Batch Export called ```Sync to Sage Intacct G/L```. Following are the steps how a staff can submit financial entries as G/L entries in Sage Intacct:
1. Staff should first prepare a Financial Batch for export, which should only contain the financial entries related to contributions otherwise it won't allow a staff to submit a batch for sage sync and will throw validation message on Export screen.
2. After creating batch for export, click on 'Close and Export batch'.
3. On the next page you will see four options to export among which  ```Sync to Sage Intacct G/L``` and ```Sync to Sage Intacct A/P``` are offered by this extension. Choose ```Sync to Sage Intacct G/L``` export option and submit. On submission it adds this financial batch in queue, later picked by a new cron job for sync.
4. There is a new [schedule job](https://docs.civicrm.org/sysadmin/en/latest/setup/jobs/) called ```Sync Batch to Intacct``` available to under CiviCRM >> Administer >> System Settings >> Scheduled Jobs. Manually execute or set this job in cron. This will pick the batch ID present in queue and will create GL batch with its entries in Intacct.
5. After completion, it will create an activity of type 'Export Accounting Batch' and has 2 attachments. Attachment as Financial_Transactions_GLEntries_timestamp.txt which contain the GL entries submitted in array format and another attachment as Financial_Transactions_Response_timestamp.txt which contain the response/error message. In case of error it will send a mail to email address defined in setting page.

Please check the screencast for demo https://gfycat.com/SpryBlushingAardvark

### Sync Grant Financial transactions to Intacct as A/P entries.

This extension post A/P entries to Intacct as one of the Financial Batch Export called ```Sync to Sage Intacct A/P```. Following are the steps how a staff can submit grant financial entries as A/P entries in Sage Intacct:

1. Staff should first prepare a Financial Batch for export, which should only contain the financial entries related to grants. (Use [Grant Program](https://github.com/JMAConsulting/biz.jmaconsulting.grantprograms/wiki/About-Grant-Program) to create grant financial entries)
2. Follow the 2-5 steps mentioned in above for G/L entries, and make sure to choose ```Sync to Sage Intacct A/P```
export option before clicking 'Close and Export batch'. At the end the same type of activity would be created but with different attachment name as ```Financial_Transactions_APEntries_timestamp.txt```

Please check the demo https://gfycat.com/gifs/detail/HelpfulCrispAmericanwigeon which present an example how to add Grant financial entries in a batch (using GrantProgram extension), and later that batch is used to create A/P entries in Sync intacct. You can verify the A/P entries created in Intacct by login to https://www.intacct.com/ia/acct/login.phtml?_ga=2.195872808.560903519.1539715399-535937962.1537438856 then navigate to Account Payable >> Vendors and then check the latest billing item.




