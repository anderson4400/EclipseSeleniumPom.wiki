Proyecto personal de como se puede aplicar POM de una manera muy ordenada. el proyecto cuenta con un Test Suiete de TESTNG para realizar las ejecuciones de los Test que tenga el proyecto este Test Suite es un XML
adjunto la imagen
![image](https://user-images.githubusercontent.com/42215687/196062554-de20b5d1-b444-4081-b728-9ea061a74fd0.png)

las "Class name" son los nombre de los test que se ejecutaran

esta estructurado de la siguiente manera:
**BasePom**:es la base donde se encuentra los steps con un constructor, que se utilizan para el proyecto como lo son las interaciones con el
navegador tales como los clic ect.

**Loging**: Contiene los elementos a interactuar en la parte de login con un metodo que realiza la accion del registro.

**AddEmployee** :  Contiene los elementos a interactuar en la parte de la ventana de addemployee con un metodo que realiza la accion del de agregar un employee.

**Logout**: Contiene los elementos a interactuar en la parte de Logout con un metodo que realiza la accion del Logout.


Los test (Login_test y AddEmployee_Test) cada uno contiene un @BeforeTest y @AfterTest ya configurado en la parte de Login_test utiliza la clase de login y para AddEmployee_Test utilizar la classe de AddEmployee, Logout y tambien Loging de esa manera reutiliza la primera parte del login para realizar 3 acciones la cuales son iniaciar seccion, agregar un addEmployee y realizar un logout.

en caso de descargar el proyecto y quieres cambiar la version del Driver sigue los siguientes pasos:
esta es la ubicacion del driver "440040POM\src\main\resources\driver" solo seria descargar otra version y remplazarlo por el actual.





