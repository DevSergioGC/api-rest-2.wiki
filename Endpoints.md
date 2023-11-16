# Products Endpoints

| Url | Method | Description | Params | 
| -------- | -------- | -------- | -------- |
| /api/product   | GET   | Get all the products registered on the database | |
| /api/product/[productId]   | GET   | Get a single product registered on the database | name, price, description, categoryId |
| /api/product   | POST | Create a new product and save it in the database | |
| /api/product/[productId] | PUT | Update a product | name, price, description, categoryId |
| /api/product/[productId] | DELETE  | Delete a product | |

# Category Endpoints