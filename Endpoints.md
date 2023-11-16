# Products Endpoints

| Url | Method | Description | Params | 
| -------- | -------- | -------- | -------- |
| /api/product   | GET   | Get all the products registered on the database | |
| /api/product/[productId]   | GET   | Get a single product registered on the database |  |
| /api/product   | POST | Create a new product and save it in the database | name, price, description, categoryId |
| /api/product/[productId] | PUT | Update a product | name, price, description, categoryId |
| /api/product/[productId] | DELETE  | Delete a product | |

# Category Endpoints

| Url | Method | Description | Params | 
| -------- | -------- | -------- | -------- |
| /api/category   | GET   | Get all the categories registered on the database | |
| /api/category/[categoryId]   | GET   | Get all the products that belongs to a single category | |
| /api/category   | POST | Create a new category and save it in the database | name, description |
| /api/category/[categoryId] | PUT | Update a category | name, description |
| /api/category/[categoryId] | DELETE  | Delete a product | |