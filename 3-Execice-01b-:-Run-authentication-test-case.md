Dans SoapUI, sélectionner le request d'authentification
Click droit
Add to test case  
Test suite : TS1  
test case : TC1  
Request : Athentication - GetToken  

Add step : properties  
Name : Vars  
Add property : token  

Put as 1st step  

Add Assertion to    Athentication - GetToken request  
Compliance, status ...  
Valid http code  
Codes : 200  

Add step : property transfer  
name : token  

add value transfer : auth  
Source : Response  
Language : JSONPath  
$.auth_token  

Target : Vars  
property : token  

Run test steps  
