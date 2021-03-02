# ## Variable Scopes, Readability, and Lambda Expression
In Java, every variable declared has a scope. This means that the visibility and use of the variables must be restricted within the scope only. In case of a local variable, it is visible from the point of its declaration to the end of the method or code block it is declared in. It is a good practice to declare a variable close to the point of its possible use. This not only enhances readability of the code but also makes debugging simpler.
`![Java coding standard](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.javaguides.net%2F2018%2F07%2Fsecure-coding-standards-for-java-serialization7.html&psig=AOvVaw3HBuk4inYOq2leUvIuWE-Z&ust=1614783636500000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCLjXhfzvke8CFQAAAAAdAAAAABAD)`

try
   Connection con = DriverManager.getConnection(DATABASE_URL,
      USERNAME,PASSWORD);
   Statement stmt = con.createStatement();
   ResultSet rs = stmt.executeQuery(SQL_QUERY)
){
   //...
}catch(SQLException e){
   e.printStackTrace();
}

***


* Observe in the code snippet how the scope of the local variables is made limited within the blocks they are declared in. The variables are invisible as soon as the block ends. Also, the code becomes more intuitive, readable, and clean.

* However, from Java 8 we can leverage lambda expressions to make the code more concise and intuitive. To illustrate the idea, note how we can club many utilities within a single line of lambda expression.