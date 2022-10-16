Proyecto personal de como se puede aplicar POM de una manera muy ordenada. el proyecto cuenta con un Test Suiete de TESTNG para realizar las ejecuciones de los Test que tenga el proyecto este Test Suite es un XML
adjunto la imagen
![image](https://user-images.githubusercontent.com/42215687/196062554-de20b5d1-b444-4081-b728-9ea061a74fd0.png)

las "Class name" son los nombre de los test que se ejecutaran

esta estructurado de la siguiente manera:
**BasePom**:es la base donde se encuentra los steps con un constructor, que se utilizan para el proyecto como lo son las interaciones con el
navegador tales como los clic ect.
![image](https://user-images.githubusercontent.com/42215687/196063098-308f4b28-95d6-458f-b381-d5d35e481712.png)

**Loging**: Contiene los elementos a interactuar en la parte de login con un metodo que realiza la accion del registro.
![image](https://user-images.githubusercontent.com/42215687/196063117-989fbe4e-e003-4d9f-a194-19175f60810a.png)

**AddEmployee** :  Contiene los elementos a interactuar en la parte de la ventana de addemployee con un metodo que realiza la accion del de agregar un employee.
![image](https://user-images.githubusercontent.com/42215687/196063274-c6ef0965-6413-4915-9e51-4856c7feae18.png)

**Logout**: Contiene los elementos a interactuar en la parte de Logout con un metodo que realiza la accion del Logout.
![image](https://user-images.githubusercontent.com/42215687/196063359-534c3e81-cf18-4a2c-9a07-2388ab1e9768.png)


Los test (Login_test y AddEmployee_Test) cada uno contiene un @BeforeTest y @AfterTest ya configurado en la parte de Login_test utiliza la clase de login y para AddEmployee_Test utilizar la classe de AddEmployee, Logout y tambien Loging de esa manera reutiliza la primera parte del login para realizar 3 acciones la cuales son iniaciar seccion, agregar un addEmployee y realizar un logout.
![image](https://user-images.githubusercontent.com/42215687/196063407-82713316-0c85-41f1-89f8-abcdab9c8353.png)
![image](https://user-images.githubusercontent.com/42215687/196063422-013e76ec-ed99-4393-beef-4db48c29124e.png)


en caso de descargar el proyecto y quieres cambiar la version del Driver sigue los siguientes pasos:
esta es la ubicacion del driver "440040POM\src\main\resources\driver" solo seria descargar otra version y remplazarlo por el actual.
![image](https://user-images.githubusercontent.com/42215687/196063470-29ce81db-16f0-454b-bf76-e8b836899abc.png)





