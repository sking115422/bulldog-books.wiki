Welcome to the backend wiki for Bulldog Books!

All API requests should be made to `localhost:3000/api/'route'`

# Book routes
## Get all books
Create a get request at `/books`

## Get single book
Create a get request at `/books/isbn`

## Create a book
Create a post request at `/books`

The request body must contain: 
```
{ 
  title, 
  author, 
  edition, 
  category, 
  cover, 
  isbn, 
  quantity, 
  buyPrice, 
  sellPrice, 
  publicationDate, 
  publisher, 
  threshold 
}
```

## Delete a book
Create a delete request at `/books/isbn`