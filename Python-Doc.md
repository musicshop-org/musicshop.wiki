# Install all requirements

Source: https://stackoverflow.com/questions/46419607/how-to-automatically-install-required-packages-from-a-python-script-as-necessary

```pip
pip install pipreqs
pip install -r requirements.txt
```

# OpenAPI configuration

Once the OpenAPI files are generated for python it's necessary to change the host in the configuration.py file from "None" to "http://localhost:8080/musicshop-1.0".

![image](https://user-images.githubusercontent.com/50778781/166449776-9acede5b-6321-4c35-97cf-cf4f5ab9c42c.png)

# Using OpenAPI with python

```python
import openapi_client.api.default_api as default_api

thomas = default_api.DefaultApi().find_albums_by_song_title('bad')
print(thomas)
```