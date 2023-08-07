# API Documentation
## In progress... Working hard :factory_worker: 

Welcome to the BookselfAPI documentation! This page provides comprehensive information about the endpoints, request/response models, and authentication mechanisms of the API.

> You can see [Swagger Documentation](https://github.com/yo1am1/BookselfAPI/blob/main/swagger.yml) right [here](https://app.swaggerhub.com/apis-docs/BIGDIEBAM/book-shelf_social_experiment/3.1-beta.1).

## API Overview

BookselfAPI is a Django REST Framework API designed to manage an online bookstore. The API allows you to perform various operations related to books, authors, orders, and users. Below are the main sections of the API:

- [Books](#books)
- [Authors](#authors)
- [Orders](#orders)
- [Users](#users)

## Base URL

The API is accessible at the following base URLs:

- Production: [https://cryptic-river-21647-7efe93940f14.herokuapp.com/api_v3/](https://cryptic-river-21647-7efe93940f14.herokuapp.com/api_v3/)
- Local Development: [http://127.0.0.1:8000/api_v3/](http://127.0.0.1:8000/api_v3/)

## Authentication

BookselfAPI uses JWT (JSON Web Token) authentication. To access secured endpoints, include the generated token in the `Authorization` header as follows:

Authorization: Bearer YOUR_ACCESS_TOKEN


## API Endpoints

### Books

- [Retrieve Books](https://github.com/yo1am1/BookselfAPI/wiki/retrieve%E2%80%90books)
- [Add New Book](https://github.com/yo1am1/BookselfAPI/wiki/retrieve%E2%80%90books)
- [Get Book by ID](#get-book-by-id)
- [Update Book by ID](#update-book-by-id)
- [Delete Book by ID](#delete-book-by-id)

### Authors

- [List Authors](#list-authors)
- [Get Author by ID](#get-author-by-id)
- [Add New Author](#add-new-author)
- [Update Author](#update-author)
- [Delete Author](#delete-author)

### Orders

- [Order New Book](#order-new-book)
- [List Orders](#list-orders)

### Users

- [User Registration](#user-registration)
- [User Login](#user-login)

For detailed information about each endpoint, including request/response examples, query parameters, and authentication requirements, please navigate to the respective section links above.

## Additional Information

For additional information about error responses, status codes, and data structures used in the API, please refer to the [Components](#components) section of the API documentation.

If you encounter any issues or have questions about the API, feel free to contact the [API Creator](https://cryptic-river-21647-7efe93940f14.herokuapp.com/portfolio) via email: [bigdiebam@gmail.com](mailto:bigdiebam@gmail.com).
