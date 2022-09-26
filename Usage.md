<p>To consume the data provided by the api you must use the generated endpoint as follows.</p>

1. Your domain address - For example if you are working on your local host you can use http://localhost/ or http://127.0.0.1/ 
2. The **api/superheroes/show** path.
3. The default system runs on port 8000 when executing the .sh file you will be able to see the domain and port where the application is running, being able to access it with said information.

<p>Endpoint example: <b>http://127.0.0.1:8000/api/superheros/show</b> </p>

# Filters

<p>There are 14 filters capable of being combined with each other or used independently.</p>
<table>
  <tr>
    <th>Filters</th>
    <th>Datatype</th>
    <th>Required</th>
   <th>Description</th>
  </tr>
 <tr>
    <td>id</td>
    <td>Integer</td>
    <td>No</td>
    <td>Id</td>
  </tr>
  <tr>
    <td>name</td>
    <td>String</td>
    <td>No</td>
    <td>Short name</td>
  </tr>
  <tr>
    <td>fullName</td>
    <td>String</td>
    <td>No</td>
   <td>Full name</td>
  </tr>
 <tr>
    <td>strength</td>
    <td>Integer</td>
    <td>No</td>
   <td>Strength</td>
  </tr>
 <tr>
    <td>speed</td>
    <td>Integer</td>
    <td>No</td>
   <td>Speed</td>
  </tr>
 <tr>
    <td>combat</td>
    <td>Integer</td>
    <td>No</td>
   <td>Combat</td>
  </tr>
 <tr>
    <td>durability</td>
    <td>Integer</td>
    <td>No</td>
   <td>Durability</td>
  </tr>
 <tr>
    <td>power</td>
    <td>Integer</td>
    <td>No</td>
   <td>Power</td>
  </tr>
 <tr>
    <td>race</td>
    <td>String</td>
    <td>No</td>
    <td>Race</td>
  </tr>
 <tr>
    <td>height_1</td>
    <td>Integer</td>
    <td>No</td>
    <td>Height</td>
  </tr>
 <tr>
    <td>weight_1</td>
    <td>Integer</td>
    <td>No</td>
    <td>Weight</td>
  </tr>
 <tr>
    <td>eyeColor</td>
    <td>String</td>
    <td>No</td>
    <td>Eye color</td>
  </tr>
 <tr>
    <td>hairColor</td>
    <td>String</td>
    <td>No</td>
    <td>Hair Color</td>
  </tr>
 <tr>
    <td>publisher</td>
    <td>String</td>
    <td>No</td>
    <td>Publisher</td>
  </tr>

</table>

# Order
<p>Additionally, you can sort the obtained records in ascending order, passing as a parameter the name of the column on which you want the order to work, this order can be combined with all the filters you want.</p>

<table>
  <tr>
    <th>Filters</th>
    <th>Datatype</th>
    <th>Required</th>
   <th>Description</th>
  <th>Example</th>
  </tr>
 <tr>
    <td>order</td>
    <td>String</td>
    <td>No</td>
    <td>Enter here the column by which you want the order to be made</td>
    <td>order = id</td>
  </tr>

</table>
<p>Passing order => id will return the records ordered by id from smallest to largest</p>

# Pagination
<p>In order to obtain records in a paginated way, the system has an initial pagination of 15 records per page automatically, if we want to change the number of records per page, we can do it in the following way:</p>
<p>Proporcionar el filtro paginate con el numero de registros de queremos optener, esto retornara la cantidad de registros solicitados y adicionalmente en la parte inferior , nos detallara la cantidad de paginas que se generaron, pudiendo acceder a la pagina que deseemos y con los registros que queremos pasando los siguientes filtros</p>

<table>
  <tr>
    <th>Filters</th>
    <th>Datatype</th>
   <th>Description</th>
  <th>Example</th>
  </tr>
 <tr>
    <td>paginate</td>
    <td>Integer</td>
    <td>Enter the number of records you want to see</td>
    <td>paginate = 15</td>
  </tr>
 <tr>
    <td>page</td>
    <td>Integer</td>
    <td>Enter the page you want to access</td>
    <td>page = 2</td>
  </tr>

</table>
<p>In this way, making a request to the following endpoint <b>domain/api/superheros/show?paginate=15&page=2</b> we will obtain records 16 to 30</p>
