# week-one-assignment-mern-stack

javascript
// insert_books.js
use plp_bookstore;

db.books.insertMany([
  {
    title: "The Great Gatsby",
    author: "F. Scott Fitzgerald",
    genre: "Classic",
    published_year: 1925,
    price: 12.99,
    in_stock: true,
    pages: 180,
    publisher: "Scribner"
  },
  {
    title: "To Kill a Mockingbird",
    author: "Harper Lee",
    genre: "Fiction",
    published_year: 1960,
    price: 14.99,
    in_stock: true,
    pages: 281,
    publisher: "J.B. Lippincott & Co."
  },
  {
    title: "1984",
    author: "George Orwell",
    genre: "Dystopian",
    published_year: 1949,
    price: 10.99,
    in_stock: false,
    pages: 328,
    publisher: "Secker & Warburg"
  },
  {
    title: "The Hobbit",
    author: "J.R.R. Tolkien",
    genre: "Fantasy",
    published_year: 1937,
    price: 16.99,
    in_stock: true,
    pages: 310,
    publisher: "George Allen & Unwin"
  },
  {
    title: "Harry Potter and the Philosopher's Stone",
    author: "J.K. Rowling",
    genre: "Fantasy",
    published_year: 1997,
    price: 19.99,
    in_stock: true,
    pages: 223,
    publisher: "Bloomsbury"
  },
  {
    title: "The Catcher in the Rye",
    author: "J.D. Salinger",
    genre: "Fiction",
    published_year: 1951,
    price: 11.99,
    in_stock: true,
    pages: 234,
    publisher: "Little, Brown and Company"
  },
  {
    title: "The Da Vinci Code",
    author: "Dan Brown",
    genre: "Mystery",
    published_year: 2003,
    price: 15.99,
    in_stock: false,
    pages: 454,
    publisher: "Doubleday"
  },
  {
    title: "The Alchemist",
    author: "Paulo Coelho",
    genre: "Fiction",
    published_year: 1988,
    price: 13.99,
    in_stock: true,
    pages: 208,
    publisher: "HarperCollins"
  },
  {
    title: "Dune",
    author: "Frank Herbert",
    genre: "Science Fiction",
    published_year: 1965,
    price: 17.99,
    in_stock: true,
    pages: 412,
    publisher: "Chilton Books"
  },
  {
    title: "The Hunger Games",
    author: "Suzanne Collins",
    genre: "Young Adult",
    published_year: 2008,
    price: 14.99,
    in_stock: true,
    pages: 374,
    publisher: "Scholastic"
  },
  {
    title: "The Shining",
    author: "Stephen King",
    genre: "Horror",
    published_year: 1977,
    price: 16.99,
    in_stock: true,
    pages: 447,
    publisher: "Doubleday"
  },
  {
    title: "Gone Girl",
    author: "Gillian Flynn",
    genre: "Thriller",
    published_year: 2012,
    price: 18.99,
    in_stock: true,
    pages: 432,
    publisher: "Crown Publishing Group"
  }
]);


// queries.js

// Task 2: Basic CRUD Operations

// 1. Find all books in a specific genre
db.books.find({ genre: "Fantasy" });

// 2. Find books published after a certain year
db.books.find({ published_year: { $gt: 2000 } });

// 3. Find books by a specific author
db.books.find({ author: "J.K. Rowling" });

// 4. Update the price of a specific book
db.books.updateOne(
  { title: "The Great Gatsby" },
  { $set: { price: 13.99 } }
);

// 5. Delete a book by its title
db.books.deleteOne({ title: "1984" });

// Task 3: Advanced Queries

// 1. Find books that are both in stock and published after 2010
db.books.find({ 
  in_stock: true, 
  published_year: { $gt: 2010 } 
});

// 2. Use projection to return only title, author, and price
db.books.find(
  { genre: "Fantasy" },
  { title: 1, author: 1, price: 1, _id: 0 }
);

// 3. Implement sorting by price (ascending)
db.books.find().sort({ price: 1 });

// 4. Implement sorting by price (descending)
db.books.find().sort({ price: -1 });

// 5. Implement pagination (5 books per page)
// Page 1
db.books.find().sort({ title: 1 }).limit(5).skip(0);

// Page 2
db.books.find().sort({ title: 1 }).limit(5).skip(5);

// Page 3
db.books.find().sort({ title: 1 }).limit(5).skip(10);

// Task 4: Aggregation Pipeline

// 1. Calculate average price of books by genre
db.books.aggregate([
  {
    $group: {
      _id: "$genre",
      averagePrice: { $avg: "$price" },
      count: { $sum: 1 }
    }
  },
  {
    $sort: { averagePrice: -1 }
  }
]);

// 2. Find author with the most books
db.books.aggregate([
  {
    $group: {
      _id: "$author",
      bookCount: { $sum: 1 }
    }
  },
  {
    $sort: { bookCount: -1 }
  },
  {
    $limit: 1
  }
]);

// 3. Group books by publication decade and count them
db.books.aggregate([
  {
    $project: {
      title: 1,
      published_year: 1,
      decade: {
        $subtract: [
          "$published_year",
          { $mod: ["$published_year", 10] }
        ]
      }
    }
  },
  {
    $group: {
      _id: "$decade",
      bookCount: { $sum: 1 },
      books: { $push: "$title" }
    }
  },
  {
    $sort: { _id: 1 }
  }
]);

// Task 5: Indexing

// 1. Create index on title field
db.books.createIndex({ title: 1 });

// 2. Create compound index on author and published_year
db.books.createIndex({ author: 1, published_year: -1 });

// 3. Demonstrate performance improvement with explain()
// Without index
db.books.find({ title: "The Hobbit" }).explain("executionStats");

// With index
db.books.find({ title: "The Hobbit" }).explain("executionStats");

// Compare compound index performance
db.books.find({ 
  author: "Stephen King", 
  published_year: { $gt: 1970 } 
}).explain("executionStats");

# PLP Bookstore MongoDB Project

This project demonstrates MongoDB CRUD operations, advanced queries, aggregation pipelines, and indexing for a bookstore database.

## Setup Instructions

### Prerequisites
- MongoDB installed locally OR MongoDB Atlas account
- MongoDB Shell (mongosh) or MongoDB Compass

### Option 1: MongoDB Atlas (Cloud)
1. Create a free account at https://www.mongodb.com/atlas
2. Create a cluster
3. Get your connection string
4. Update the connection string in the scripts if needed

### Option 2: Local MongoDB
1. Install MongoDB Community Edition
2. Start MongoDB service
3. Use default connection string: `mongodb://localhost:27017`

### Running the Project

1. **Start MongoDB**
   ```bash
   mongosh
