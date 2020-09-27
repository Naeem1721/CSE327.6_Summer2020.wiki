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
    private String rollNo; 
    private String name; 
     
    public String getRollNo() 
    { 
        return rollNo; 
    } 
     
    public void setRollNo(String rollNo)  
    {
        this.rollNo = rollNo; 
    } 
     
    public String getName()  
    { 
        return name; 
    }
     
    public void setName(String name)  
    { 
        this.name = name; 
    } 
} 
  
class StudentView  
{ 
    public void printStudentDetails(String studentName, String studentRollNo) 
    { 
        System.out.println("Student: "); 
        System.out.println("Name: " + studentName); 
        System.out.println("Roll No: " + studentRollNo); 
    } 
} 
  
class StudentController  
{ 
    private Student model; 
    private StudentView view; 
  
    public StudentController(Student model, StudentView view) 
    { 
        this.model = model; 
        this.view = view; 
    } 
  
    public void setStudentName(String name) 
    { 
        model.setName(name);         
    } 
  
    public String getStudentName() 
    { 
        return model.getName();         
    } 
  
    public void setStudentRollNo(String rollNo) 
    {
        model.setRollNo(rollNo);        
    } 
  
    public String getStudentRollNo()
    { 
        return model.getRollNo();        
    } 
  
    public void updateView() 
    {                 
        view.printStudentDetails(model.getName(), model.getRollNo()); 
    }     
} 
  
class MVCPattern  
{ 
    public static void main(String[] args)  
    { 
        Student model  = retriveStudentFromDatabase(); 
  
        StudentView view = new StudentView(); 
  
        StudentController controller = new StudentController(model, view); 
  
        controller.updateView(); 
  
        controller.setStudentName("Vikram Sharma"); 
  
        controller.updateView(); 
    }
  
    private static Student retriveStudentFromDatabase() 
    { 
        Student student = new Student(); 
        student.setName("CSE327"); 
        student.setRollNo("1721"); 
        return student; 
    } 
      
}
