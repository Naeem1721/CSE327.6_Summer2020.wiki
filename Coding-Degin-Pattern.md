### We follow MVC degin pattern
The Model View Controller (MVC) design pattern specifies that an application consist of a data model, presentation information, and control information. The pattern requires that each of these be separated into different objects. <br>
MVC is more of an architectural pattern, but not for complete application. MVC mostly relates to the UI / interaction layer of an application. You’re still going to need business logic layer, maybe some service layer and data access layer.<br>
UML Diagram MVC Design Pattern


<br>
Design components<br><br>

The Model contains only the pure application data, it contains no logic describing how to present the data to a user.<br>
The View presents the model’s data to the user. The view knows how to access the model’s data, but it does not know what this data means or what the user can do to manipulate it.<br>
The Controller exists between the view and the model. It listens to events triggered by the view (or another external source) and executes the appropriate reaction to these events. In most cases, the reaction is to call a method on the model. Since the view and the model are connected through a notification mechanism, the result of this action is then automatically reflected in the view.<br>
Let’s see an example of MVC Design Pattern.<br>

filter_none<br>
edit<br>
play_arrow<br><br>

brightness_4<br>
class Student  <br>
{ <br>
    private String rollNo; <br>
    private String name; <br><br>
     
    public String getRollNo()  <br>
    { <br>
        return rollNo; <br>
    } <br><br>
     
    public void setRollNo(String rollNo)  <br>
    { <br>
        this.rollNo = rollNo; <br>
    } <br><br>
     
    public String getName()  <br>
    { <br>
        return name; <br>
    } <br><br>
     
    public void setName(String name)  <br>
    { <br>
        this.name = name; <br>
    } <br>
} <br><br>
  
class StudentView  <br>
{ <br>
    public void printStudentDetails(String studentName, String studentRollNo) <br>
    { <br>
        System.out.println("Student: "); <br>
        System.out.println("Name: " + studentName); <br>
        System.out.println("Roll No: " + studentRollNo); <br>
    } <br>
} <br><br>
  
class StudentController  <br>
{ <br>
    private Student model; <br>
    private StudentView view; <br><br>
  
    public StudentController(Student model, StudentView view) <br>
    { <br>
        this.model = model; <br>
        this.view = view; <br>
    } <br><br>
  
    public void setStudentName(String name) <br>
    { <br>
        model.setName(name);         <br>
    } <br><br>
  
    public String getStudentName() <br>
    { <br>
        return model.getName();         <br>
    } <br><br>
  
    public void setStudentRollNo(String rollNo) <br>
    { <br>
        model.setRollNo(rollNo);         <br>
    } <br><br>
  
    public String getStudentRollNo() <br>
    { <br>
        return model.getRollNo();         <br>
    } <br><br>
  
    public void updateView() <br>
    {                 <br>
        view.printStudentDetails(model.getName(), model.getRollNo()); <br>
    }     <br>
} <br><br>
  
class MVCPattern  <br>
{ <br>
    public static void main(String[] args)  <br>
    { <br>
        Student model  = retriveStudentFromDatabase(); <br><br>
  
        StudentView view = new StudentView(); <br><br>
  
        StudentController controller = new StudentController(model, view); <br><br>
  
        controller.updateView(); <br><br>
  
        controller.setStudentName("Vikram Sharma"); <br><br>
  
        controller.updateView(); <br>
    } <br><br>
  
    private static Student retriveStudentFromDatabase() <br>
    { <br>
        Student student = new Student(); <br>
        student.setName("CSE327"); <br>
        student.setRollNo("1721"); <br>
        return student; <br>
    } <br><br>
      
}
