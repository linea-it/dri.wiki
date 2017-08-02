# New apps

* Run the follow command to create the new app, here called `your_app_name`:

```
cd ~/dri
source env/bin/activate
cd api
python manage.py startapp your_app_name
```

* Add the app `your_app_name` in the var list PROJECT_APPS inside `~/dri/api/dri/settings/defaults.py`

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

## Naming convention
* See [Naming convention](https://github.com/linea-it/dri/wiki/Naming-convention) before coding.

## New Model 

* Create the new model, here called `YourModel`, inside ~/dri/api/your_app_name/models.py:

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

* Register the new model adding the information in the file inside ~/dri/api/your_app_name/admin.py, like the follow:

```
from django.contrib import admin

# Register your models here.
from .models import YourModel

admin.site.register(YourModel)
```



## New Serializer

* Create the new serializer inside ~/dri/api/your_app_name/serializers.py:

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

* Create the new view inside ~/dri/api/your_app_name/views.py:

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

* Add the follows line to the ~/dri/api/dri/urls.py:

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
