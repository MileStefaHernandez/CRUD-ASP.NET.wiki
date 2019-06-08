# **Creation of a CRUD with ruby ​​ASP.NET**
## **Description**
In this course you will learn the basics to perform the 4 basic operations for the development of systems Create, Retrieve, Update, Delete, using Entity FrameWork and the Repository pattern.We will create an empty ASP.NET MVC project from Visual Studio that you can download from the Microsoft site. We are going to use the Microsoft SQL Server database in its version 2017 Express edition, downloading it from the Microsoft site.

![imagen de inicio](https://user-images.githubusercontent.com/51369982/58925857-b2c41e80-870e-11e9-9b93-94685a5dd0f2.PNG)

1. Select file-> new -> project like this:

![Captura de pantalla (4)](https://user-images.githubusercontent.com/51369982/58925946-06cf0300-870f-11e9-9d51-6018630d9303.png)

2. When giving new project gives us the option to apply the framework so we select web-> ASP.NET Application (.Net framewok) -> Accept remember to name our project

![Captura de pantalla (5)](https://user-images.githubusercontent.com/51369982/58926019-44cc2700-870f-11e9-8692-3e760aeaf40d.png)

![Captura de pantalla (9)](https://user-images.githubusercontent.com/51369982/58926056-61685f00-870f-11e9-88e5-db7caaeb12f6.png)

3. It takes us to the next option which will allow us to use the framework to get the correct way there then we select -> MVC -> Accept.

![Captura de pantalla (7)](https://user-images.githubusercontent.com/51369982/58926107-8b218600-870f-11e9-827a-df197c682270.png)

4. Once our project has been created, a series of folders should appear to make a mess of ourselves. All this is automatic of visual study.

![Captura de pantalla (8)](https://user-images.githubusercontent.com/51369982/58926165-d20f7b80-870f-11e9-8b68-9fc84082cc59.png)

5. The architecture pattern of Model-View-Controller (MVC) separates an application into three main components: Model, view and controller. The MVC pattern helps create applications that are easier to update and test than traditional monolithic applications. MVC-based applications contain: Model, Controller and View.

Models: classes that represent the data of the application. The model classes use validation logic to apply the business rules for that data. Typically, model objects retrieve and store the state of the model in a database. In this tutorial, a Movie model retrieves movie data from a database, provides it to the view, or updates it. The updated data is written in a database. According to this we proceed to create our model.

![Captura de pantalla (10)](https://user-images.githubusercontent.com/51369982/58930087-ab594100-871f-11e9-91cd-f46310a1070e.png)

![Captura de pantalla (11)](https://user-images.githubusercontent.com/51369982/58930269-3f2b0d00-8720-11e9-8fe4-291e2f4baf18.png)

![Captura de pantalla (12)](https://user-images.githubusercontent.com/51369982/58930318-6b468e00-8720-11e9-8325-f1d40636302e.png)

6. Drivers: classes that control browser requests. They retrieve the model data and call view templates that return a response. In an MVC application, the view only shows information; the controller controls the interaction of the users and the data they enter, and responds to them. For example, the controller controls the routing data and query string values ​​and passes these values ​​to the model. The model can use these values ​​to consult the database. In the same way as creamoas our model we also create our controller

![Captura de pantalla (13)](https://user-images.githubusercontent.com/51369982/58930378-aea0fc80-8720-11e9-8a11-4aa1dd3bd083.png)

We use the third option since you are going to work from scratch with our controller.

![Captura de pantalla (14)](https://user-images.githubusercontent.com/51369982/58930401-cd06f800-8720-11e9-9930-cae6857b2cb8.png)

Remember to give our controller a name

![Captura de pantalla (15)](https://user-images.githubusercontent.com/51369982/58930435-fb84d300-8720-11e9-930f-ebd3274755e7.png)

![Captura de pantalla (16)](https://user-images.githubusercontent.com/51369982/58930458-11929380-8721-11e9-8272-7c762ea49194.png)

7. Views: Views are the components that show the user interface (UI) of the application. In general, this user interface shows the model data. We make one so that we can observe our app

![Captura de pantalla (17)](https://user-images.githubusercontent.com/51369982/58930494-4a326d00-8721-11e9-82fc-abaf951bddbc.png)
![Captura de pantalla (18)](https://user-images.githubusercontent.com/51369982/58930528-6c2bef80-8721-11e9-912b-140c0aeb3293.png)
![Captura de pantalla (52)](https://user-images.githubusercontent.com/51369982/58930691-199f0300-8722-11e9-9ad4-a77f4fb292c5.png)

So far we have created the MVC that will allow the creation of our CRUD only we have the programming of each of them to be visible our app.

 ## **Create Table Data access**
Add a new folder with your respective name; Once created our folder we proceed to create a new model that will allow us to consult - delete - update data that are in the model but when modified they will be reflected in the view.

![Captura de pantalla (20)](https://user-images.githubusercontent.com/51369982/58930755-73073200-8722-11e9-92fc-b01d5fe298da.png)

![Captura de pantalla (21)](https://user-images.githubusercontent.com/51369982/58930809-b82b6400-8722-11e9-9fc5-de40bd82ca21.png)
## **Create UserDao**
the name that we will give you is Dao user then with the programming you will understand it better.
![Captura de pantalla (23)](https://user-images.githubusercontent.com/51369982/58930855-fcb6ff80-8722-11e9-8ba3-fb3d8656e832.png)

![Captura de pantalla (24)](https://user-images.githubusercontent.com/51369982/58930918-253ef980-8723-11e9-90bf-cf53941e0038.png)

 ## **Create Data Model UserDataModel**

![Captura de pantalla (26)](https://user-images.githubusercontent.com/51369982/58930962-59b2b580-8723-11e9-8f13-576f3b3d5b9f.png)

![Captura de pantalla (27)](https://user-images.githubusercontent.com/51369982/58931021-97afd980-8723-11e9-947a-543c49d3d8dd.png)

 ## **Create UserDataModel (DataBase)**
The MVC object controls the task of connecting to the database and assigning objects to the records in the database. The database context is registered with the dependency insertion container in the file's file, here we will create our database so that it can later be visible.
Go to the server browser -> data connection -> create a new database remember to name our database and then call it in our MVC.

![Captura de pantalla (28)](https://user-images.githubusercontent.com/51369982/58931073-d9d91b00-8723-11e9-9211-019dfc4ceb71.png)

![Captura de pantalla (30)](https://user-images.githubusercontent.com/51369982/58931132-14db4e80-8724-11e9-83aa-23c56addb177.png)

![Captura de pantalla (31)](https://user-images.githubusercontent.com/51369982/58931174-418f6600-8724-11e9-81da-4f63b2795475.png)

![Captura de pantalla (32)](https://user-images.githubusercontent.com/51369982/58931217-78657c00-8724-11e9-9fec-34abd2ed8948.png)

## **Create Table Users**
Created our database we proceed to create a table where the user's data will be stored with necessary information in this way we give the option -> Add new table and access the user's information.

![Captura de pantalla (33)](https://user-images.githubusercontent.com/51369982/58931263-ae0a6500-8724-11e9-9f93-dfcb3e2d5896.png)

![Captura de pantalla (34)](https://user-images.githubusercontent.com/51369982/58931327-ef027980-8724-11e9-9b89-656e6c996955.png)

![Captura de pantalla (35)](https://user-images.githubusercontent.com/51369982/58931347-06d9fd80-8725-11e9-8fc2-8b01a838383f.png)

we do the same to obtain the country and gender information that we are using in this case; Here we must take into account the name of the table and the way in which the gender and country table interact with the foreign key that we will assign.

![Captura de pantalla (36)](https://user-images.githubusercontent.com/51369982/58931370-1bb69100-8725-11e9-90fa-8ebea2013bf6.png)

![Captura de pantalla (56)](https://user-images.githubusercontent.com/51369982/58976104-4c7de100-878c-11e9-89f4-1699610baff4.png)

![Captura de pantalla (57)](https://user-images.githubusercontent.com/51369982/58976173-71725400-878c-11e9-8cea-a314d825c820.png)

Stored the information and without any error we proceed to update our database.

![Captura de pantalla (37)](https://user-images.githubusercontent.com/51369982/58931409-3be65000-8725-11e9-875a-7cb70519af2b.png)
![Captura de pantalla (38)](https://user-images.githubusercontent.com/51369982/58931461-63d5b380-8725-11e9-8a1b-69322e67fc18.png)

 ## **Create UserDataModel**

To be able to call our database from the model we are going to create a folder with your name that we want to give you. We give it the name -> Add-> New elmento -> select Data -> the first option -> when we add the name it is necessary that it recognizes it as .edmx so that what is stored in the database can be visible in the view.

![Captura de pantalla (39)](https://user-images.githubusercontent.com/51369982/58931492-7fd95500-8725-11e9-9b1a-a05d91cc4711.png)

![Captura de pantalla (53)](https://user-images.githubusercontent.com/51369982/58931731-71d80400-8726-11e9-8e3f-6098970da2ac.png)

Followed by another option that works with the database that depends on the database that we have, we will handle the first option -> EF design from the database -> next.

![Captura de pantalla (42)](https://user-images.githubusercontent.com/51369982/58931749-8ae0b500-8726-11e9-84de-5d6bea24ca2e.png)

Here we create the database that we will call from the model, it gives us an automatic name and we only tell it -> next -> we select the tables with which we will work and -> next -> accept -> accept and we have created our access to the database that we will then call from the model.

![Captura de pantalla (43)](https://user-images.githubusercontent.com/51369982/58931786-acda3780-8726-11e9-8536-4d68dcf4f794.png)

![Captura de pantalla (51)](https://user-images.githubusercontent.com/51369982/58931880-07739380-8727-11e9-8ffb-426ad1a2133e.png)

![Captura de pantalla (54)](https://user-images.githubusercontent.com/51369982/58931932-4570b780-8727-11e9-825b-628c3cf1b3a5.png)

![Captura de pantalla (55)](https://user-images.githubusercontent.com/51369982/58931948-58838780-8727-11e9-89fd-d530ecc9a78e.png)

When we accept it, it creates a diagram in which the tables are related to each other and in this way we will have access to the elements of the tables.

![Captura de pantalla (49)](https://user-images.githubusercontent.com/51369982/58932014-8cf74380-8727-11e9-9b5c-a450efdae72a.png)

## **Programming MVC**
So far what we have done is: create our MVC, database, user data model (connection to the database) now we proceed to the programming of our MVC so that we can make our CRUD according to the data we have.

Let's start with defining the model we go to a user model; we are going to create a class in which we define the data that will be stored as name, telephone, etc. In addition we must also give it an adequate size to store data that should be the same as the tables stored previously.

       public class UserModel{
       [Display (Name = "Name full")]
       [StringLength (maximumLength: 50)]
       public string Name { get; set; }

       [Display (Name = "Email")]
       [StringLength(maximumLength: 60, MinimumLength = 10)]
       [DataType (dataType:DataType.EmailAddress)]
       [EmailAddress]`
       public string Email { get; set; }

       [StringLength(maximumLength: 30)]
       [Display (Name = "Country of origin")]
       public string Country { get; set; }

        [Display (Name = "Sex")]
        public string Gender { get; set; }
       }

When creating our model you must also interact with the view and the controller accordingly, we must add them to the model by calling them using like this:

      using System.ComponentModel.DataAnnotations;

      using Usuarios.Models.DataAccess;

Show Data using a list of user

        public List<UserModel> Lista { get; set; }

This operation will allow saving users in a database.

        public void SaveUser() {
            //1. instantiate the dao
            'UserDao xyz = new UserDao();'
            //2. invoke the save method
            'xyz.Created(this);'
        }

This method consults all the users from database
        
        public List<UsuarioModel> ObtainUsers()
        {
            1. instantiate the dao
            UserDao dao = new UseroDao();
            2. return the list of users from the dao
            return dao.Consult();
        } 

In this way we add the information to the controller so that it becomes dynamic with the model; Like the model, the controller is in charge of sending information to the view so that the stored can be made visible for this we create a class calling at sight (Index created).

        public ActionResult Index(){}

we will generate the countries in a drop-down list but you can instantiate them as username and equal to the other data
            
            List<SelectListItem> CountriesRenderize = new List<SelectListItem>();
            CountryModel micountryx = new CountryModel();
            var listCountry=micountryx.ObtainCountrys();
            foreach(var item in listCountry)
            {
                SelectListItem i = new SelectListItem();
                i.Text = item.Name;
                i.Value = item.Code;
                CountriesRenderize.Add(i);
            }

            ViewBag.MyCountries = CountriesRenderize;
            return View();
        }

        [HttpPost]
        public ActionResult Index(UserModel userModel)
        {
            if (ModelState.IsValid) { 
                userModel.SaveUser();
               //let's call the success screen
                return RedirectToAction("Saved Successful");
            }
            else
            {
                return View(userModel);
            }

        }

        public ActionResult Saved Successful()
        {
            return View();
        }

        public ActionResult ShowUsers()
        {
            UserModel usu = new UserModel();
            usu.List = usu.ObtainUsers();
            return View(usu);
        }

Realized our actions in the controller we go to the view created as it handles the functions in html will show the data that in the model and controller we request in the following way.

To be visible the data we must call the model from the view in this way in the first line:
  @model Usuarios.Models.UsuarioModel

In the same way that we generate data in html we will do it in ASP.NET.

        <h2>New  subscription</h2>
        @using (Html.BeginForm("Index", "User, FormMethod.Post)) {
        <div class="form-group">
             @Html.LabelFor(k => k.Name)
             @Html.TextBoxFor(k => k.Name, new { @class = "form-control" })`
             @Html.ValidationMessageFor(k => k.Name," ", new { @class = "form-text text-danger" })
        </div>`

        <div class="form-group">
             @Html.LabelFor(k => k.Email)
             @Html.TextBoxFor(k => k.Email, new { @class = "form-control" })
             @Html.ValidationMessageFor(k=>k.Email,"", new { @class = "form-text text-danger" })
       </div>

       <div class="form-group">
            @Html.LabelFor(k => k.Country)
            @Html.DropDownListFor(k=>k.Country, (IEnumerable<SelectListItem>)ViewBag.MyCountries, new { @class = "form- 
            control"})
            @Html.ValidationMessageFor(k => k.Country, "", new { @class = "form-text text-danger" })
       </div>

        <div class="form-group">`
            @Html.LabelFor(k => k.Gender)`
            male @Html.RadioButtonFor(k => k.Gender, "M")
            female @Html.RadioButtonFor(k => k.Gender, "F")
            @Html.ValidationMessageFor(k => k.Gender, "", new { @class = "form-text text-danger" })
       </div>

       <div class="form-group">
            <button class="btn btn-success" type="submit">Subscribe!!</button>
       </div>
       }

This is how our vision is once this process is complete

![Captura de pantalla (58)](https://user-images.githubusercontent.com/51369982/59140429-a0dab980-8962-11e9-8cc7-be056ebfd328.png)

![Captura de pantalla (59)](https://user-images.githubusercontent.com/51369982/59140518-33c82380-8964-11e9-99f4-e209ed0dccaf.png)

Add the data and save what we have stored creating an additional view that does not ensure that if the data was saved:
     @{
     viewBag.Title = "Saved Successful";
     }
    <h2> User saved successfully</h2>
    <a href="/User/ObtenerUsuarios" class="btn btn-success">Ver list of user &raquo;</a>

![Captura de pantalla (60)](https://user-images.githubusercontent.com/51369982/59140521-48a4b700-8964-11e9-9b1c-2771392fa64e.png)

![Captura](https://user-images.githubusercontent.com/51369982/59140671-7559ce00-8966-11e9-8bb5-1044d552c5e8.PNG)

Store several data and once shown in the table we proceed to the data can be;
Created, Updated, Deleted in this way:To edit the data we go to the controller to create another class that allows to modify the user.

         Public ActionResult Modify (Decimal Id)
         {
          Return Countries ();
          UserModel usu = new UserModel ();
          usu = usu.ObtainUser (Id);
          back See (usu);
          }

Then we go to the model to add to the modification method.

       Public list <UserModel> ConsultUsers ()
       {
          //1. Instancie  Dao
          Useranda userDao = new Useranda ();
         // two. Summon the dao
         List <UserModel> results = userData.Consult ();
         // 3. Include business validations
         // 4. Return the guest
         return results
         }

         Update of public void user ()
         {
         Useranda userDao = new Useranda ();
         Dao.Update user (this);
         }

In the same way you must show the changes made by modifying them, we can create another view to see the changes made

In the same way it must show the changes made when modifying them we can create another view to see the changes made as the index only that we will no longer call the index but the method of modifying
          @using (Html.BeginForm ("**Modify**", "User", FormMethod.Post))

![Captura de pantalla (62)](https://user-images.githubusercontent.com/51369982/59140856-147fc500-8969-11e9-9c21-623f33fa7602.png)

![Captura de pantalla (63)](https://user-images.githubusercontent.com/51369982/59140864-3ed18280-8969-11e9-9149-bfe98f8318f0.png)

![Captura de pantalla (64)](https://user-images.githubusercontent.com/51369982/59140869-4ee96200-8969-11e9-8195-e288ef285aad.png)

![Captura de pantalla (65)](https://user-images.githubusercontent.com/51369982/59140874-645e8c00-8969-11e9-8832-3c7ddef01815.png)

In this way we finalize I hope its help now we will do it for Country and Gender adicoonal that the task of data deletion.



