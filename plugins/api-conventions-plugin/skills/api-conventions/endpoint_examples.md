## Creating a RESTful API with FASTapi

REST ensures stateless communication, meaning each request fromt he client contatins all the information needed to process it, without relying on previous interactions.
This ensures that the API is reliable and scalable.


### Example starting point for a FASTapi script.

tHE FOLLOWING CREATES A SIMPLE FastAPI app with a GET endpoint.

```python

from fastapi import FastAPI

# create a fastapi app instance
app = FastAPI()

# simple GET endpoint
@app.get("/hello")
def say_hello():
    return {"message": "Hello!"}



# simple POST request
@app.post("/endpoint")
def function_name(data: dict):
    return {"message": "Success", "data": data}

```

The return values should always be in JSON. The return JSON object should be formed based on the logical flow of the code and then returned. For example, at the beginning we initialise a return json object, after that, based on cases and error handling the json should contain the relevant message and data. If for some reason the process fails, the message returned should be something reflective of that, not the simple "Success".

You should take advntage of response_model in FastAPI to let it know what type of output we want the endpoint to return. FastAPI will automatically handle the filtering of data if we pass a superclass of the class used as the response model.


