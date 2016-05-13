when we used spring code in our project then resource not found error occurred  for images , bootstrap,js,css, 
fonts  link then we have to Add the following code separetely for all the resources in servlet  dispatcher xml file <mvc:resources mapping="/package of ur resources/**" location="/package of ur resources/" /> 
if they are in same folder then only one mapping is required.

