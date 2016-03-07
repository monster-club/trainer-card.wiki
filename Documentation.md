### Frameworks

**[Falcon](http://falcon.readthedocs.org/en/latest/)**: Falcon is a Sinatra-_esque_ framework for Python. There are some noticeable differences. But in spirit, they are very similar.

### Libraries

**[Gunicorn](http://gunicorn.org/#quickstart)**: Like Starman, Passenger, etc. Gunicorn is an application server. We don't use it directly in code, it is used to host Trainer Card. it is invoked like ```gunicorn app:api```

**[Pymongo](https://api.mongodb.org/python/current/)**: Pymongo is a Python driver for MongoDB databases.

**[PyJWT](https://pyjwt.readthedocs.org/en/latest/)**: PyJWT is a library for encrypting and decrypting JWTs (JSON Web Tokens)

**[Passlib](http://pythonhosted.org/passlib/)**: Passlib is an amazing Python library that implements tons of different hashing methods. [Here is](http://pythonhosted.org/passlib/new_app_quickstart.html#bcrypt) a link to it's bcrypt interface that we use for hashing user passwords.

**[Bcrypt](https://pypi.python.org/pypi/bcrypt/2.0.0)**: We do not call the bcrypt library directly in our code. It is a dependency of Passlib for using it's bcrypt interface. It's documentation is included here for completeness.