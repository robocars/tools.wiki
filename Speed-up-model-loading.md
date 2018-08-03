Model loading speed can be boosted up to 5 times by separating model description and weights.

# Saving the model

At the end of training you can add the following code to save into separate files:

```
# make sure we save best model : load it from best saved file
model = keras.models.load_model('./model/model_cat')
model.save_weights('./model/model_cat.h5')
model_json = model.to_json()
with open('./model/model_cat.json', "w") as json_file:
    json_file.write(model_json)
json_file.close()
```

# Loading model

```
from keras.models import model_from_json
json_file = open("./model/model_cat.json", 'r')
loaded_model_json = json_file.read()
json_file.close()
model = model_from_json(loaded_model_json)
model.load_weights("./model/model_cat.h5")
```
