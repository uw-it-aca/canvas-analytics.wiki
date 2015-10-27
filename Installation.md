
Prerequisites

    A Python installation (2.7 or greater)
    pip or easy_install
    git

Step-by-step

    If you don't have it already, install virtualenv:

    $ pip install virtualenv

    if you don't have pip, you may be able to:

    $ easy_install virtualenv

     

    Checkout the master of the canvas-analytics project:

    $ git clone https://github.com/uw-it-aca/canvas-analytics.git

    Turn canvas-analytics into a virtualenv:

    $ virtualenv  canvas-analytics   

    Activate your virtualenv:

    cd canvas-analytics
    source bin/activate

    Install required Python packages with pip (make sure you have that period at the end):

    $ pip install -r requirements.txt

    Create a django project in the canvas-analytics dir:

    $ django-admin.py startproject project .

    That '.' at the end is important!

    Modify at least the following settings in project/settings.py:
        INSTALLED_APPS
        (add: 'analytics')

    $ python manage.py syncdb
    $ python manage.py migrate

