# Entity class

Nearly all models in Kanka are based on the concept of entities, as described in the [documentation](https://kanka.io/en/docs/1.0/entities).

***

## Attributes

**client:** KankaClient object this Entity is part of.

**child:** [Child object](https://github.com/thatGuySpectre/pykanka/wiki/Child-classes), depending on the Entity type.

**data:** Nested Object that holds the entity data. Its parameters are:

* id
* name
* type
* child_id
* campaign_id 
* is_private
* is_attribute
* is_template 
* tags
* tooltip
* updated_at
* updated_by
* created_at
* created_by
* header_image
* image_uuid

***

## Methods

```python
@classmethod
def from_id(client: KankaClient, entity_id: int, child: GenericChildObject = None)
```

**client:** KankaClient object this Entity is part of.

**entity_id:** Entity ID of the Entity to be requested.

**child:** Existing [Child object](https://github.com/thatGuySpectre/pykanka/wiki/Child-classes), depending on the Entity type. If none is given, it is constructed from the request response.

**_returns:_** Entity object.

***

```python
@classmethod
def from_json(client: KankaClient, content: Union[str, dict])
```

**client:** KankaClient object this Entity is part of.

**content:** Either a json string or a dictionary representing an Entity.

**_returns:_** Entity object.

***

```python
def to_json()
```

**_returns:_** json string representing this Entity object.