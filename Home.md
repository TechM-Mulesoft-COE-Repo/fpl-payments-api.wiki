
###  Description:    
Customer walks in to Walgreens and pays the bill for FPL/Gulf, Vendor enters the customer number in the system/scans, 
system picks customer number, validates against central customer DB, identify the customer source system (Two backend sources/billing engines) 
and send the request to that system

### API'S:
1) One Experience Api.
2) One Process Api.
3) Four System Api's.

1) Experience Api:--
                 Experience Api send the request to that Process Api and get the response from process Api and send to the caller.
2) Process Api:-- 
               Process Api send the request to that central customer DB system Api and get response, validates against central customer DB identify the customer source system and send the request to that system Api, get the response from corresponding bulling system Api and send to the Experience Api.

3) System Api:-- System Api send the request to that corresponding Moc api and get the response from moc api, send the response to the process api.
              
 


