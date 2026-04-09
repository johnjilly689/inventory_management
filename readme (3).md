What is a Repository?
In PostgreSQL + Node.js, when you want to talk to the database you write queries manually:
js// Get all products
const result = await pool.query('SELECT \* FROM product');

// Get product by ID
const result = await pool.query('SELECT \* FROM product WHERE id = $1', [id]);

// Insert product
const result = await pool.query(
'INSERT INTO product (name, category, price, stock_quantity) VALUES ($1, $2, $3, $4)',
[name, category, price, stockQuantity]
);

// Delete product
const result = await pool.query('DELETE FROM product WHERE id = $1', [id]);
You write every SQL query yourself.
In Spring Boot — you write zero SQL. You just create an interface and Spring Boot writes all the queries for you automatically.

What is an Interface?
Before we create the repository, you need to understand interface because it's a new concept.
In Node.js there is no direct equivalent. But think of it like this:
js// In Node.js you write the full function
async function getAllProducts() {
const result = await pool.query('SELECT \* FROM product');
return result.rows;
}
In Java, an interface just says "these methods will exist" — without writing HOW they work:
java// Interface — just a promise that these methods exist
public interface ProductRepository {
List<Product> findAll(); // someone else implements this
Optional<Product> findById(); // someone else implements this
}
Think of interface like a contract — it says what methods exist but doesn't write the logic. Spring Boot then fulfills the contract automatically.

Step 1: Create the Repository file
Navigate to:
src → main → java → com → shop → inventory
Right click inventory folder → New → Package → type repository → Enter
Right click repository folder → New → Java Class → type ProductRepository → and this time select Interface (not Class!)

Step 2: Write the Repository
javapackage com.shop.inventory.repository;

import com.shop.inventory.model.Product;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {

}
That's it. The body is completely empty. 🤯

Let me explain every part:
@Repository

Tells Spring Boot: "This is a database layer component."
Like labelling a file productDB.js so everyone knows its job.

public interface ProductRepository

We are creating an interface named ProductRepository.
Not a class — an interface. Just a contract.

extends JpaRepository<Product, Long>

extends = inheritance. We are saying:
"Inherit everything from JpaRepository."

JpaRepository is Spring Boot's built-in interface that already has all SQL queries written inside it.

<Product, Long> = we are telling it:

Product → which table to query
Long → the data type of the Primary Key (our id is Long)

What do you get for free?
By just writing that one line extends JpaRepository<Product, Long>, Spring Boot gives you all of these automatically:
Method Spring Boot gives youSQL it runsfindAll()SELECT _ FROM productfindById(id)SELECT _ FROM product WHERE id = ?save(product)INSERT INTO product (...)deleteById(id)DELETE FROM product WHERE id = ?existsById(id)SELECT COUNT(\*) WHERE id = ?
You get all of this for free — zero SQL written.
