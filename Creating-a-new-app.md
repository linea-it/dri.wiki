# New apps

* Run the follow command to create the new app, here called `your_app_name`:

```
django-admin.py startapp your_app_name
```

* Add the app `your_app_name` in the var list PROJECT_APPS inside `~/DRI/api/dri/settings/defaults.py`

```
    'handlers': {
        [...]
        'your_app_name': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': os.path.join(LOG_DIR, 'your_app_name.log'),
            'formatter': 'verbose'
        },
    },
    'loggers': {
        [...]
        'your_app_name': {
            'handlers': ['your_app_name'],
            'level': 'DEBUG',
        },
    }
```



## New classes


* Naming convention:

The Class (table) names are in `CamelCase`, while the variable case are in C++ standard `lowercase_separated_by_underscores`.

All tables attribute should have a prefix of tree characteres. This prefix is composed by the first letter of table name follow by the follow first 2 consonant. If there is no sufficient consonant, the first vocal letters was taken starting from the 2^ character of the name. If a table name is a composed of more words, as `CamelCase`, the first word of each capital letter is taken as prefix, follow by the consonants and then the vocals of the last words. Ex `ccs_camel_case_prefix` is a good table attribute for the model named `CamelCase`.



## New Model 

* Create the new model, here called `YourModel`, inside ~/DRI/api/your_app_name/models.py:

```
from django.db import models

import logging
logger = logging.getLogger(__name__)


# Create your models here.
class YourModel(models.Model):

    ymd_name = models.CharField(
        max_length=128, verbose_name='Internal Name')
    ymd_display_name = models.CharField(
        max_length=128, verbose_name='Display Name')

    def __str__(self):
        return self.ymd_display_name
```

* Register the new model adding the information in the file inside ~/DRI/api/your_app_name/admin.py, like the follow:

```
from django.contrib import admin

# Register your models here.
from .models import YourModel

admin.site.register(YourModel)
```



## New Serializer

* Create the new serializer inside ~/DRI/api/your_app_name/serializers.py:

```
import logging

from rest_framework import serializers
from .models import YourModel

logger = logging.getLogger(__name__)


class YourModelSerializer(serializers.HyperlinkedModelSerializer):

    class Meta:

        model = YourModel

        fields = (
            'id',
            'ymd_name',
            'ymd_display_name'
        )
```



## New View

* Create the new view inside ~/DRI/api/your_app_name/views.py:

```
import logging

from rest_framework import viewsets
from .models import YourModel
from .serializers import YourModelSerializer

logger = logging.getLogger(__name__)


# Create your views here.
class YourModelViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows <your_model> to be viewed or edited
    """

    queryset = YourModel.objects.all()
    serializer_class = YourModelSerializer
    search_fields = ('ymd_name', 'ymd_display_name')
    filter_fields = ('id', 'ymd_name', 'ymd_display_name')
    ordering_fields = ('id', 'ymd_name', 'ymd_display_name')
```

* Add the follows line to the ~/DRI/api/dri/urls.py:

```
from your_app_name import views as your_app_name_views
# ...
router.register(r'<yourmodel>', your_app_name_views.YourModelViewSet)
```



## Migrate the model

```
python manage.py makemigrations
python manage.py migrate
```



## Run the server and test

```
python manage.py runserver
firefox http://localhost:8000/
```
