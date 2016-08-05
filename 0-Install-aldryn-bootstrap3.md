## How to install it on your Aldryn site

> add a new project and select the aldryn bootstrap3 boilerplate

[view example](https://www.dropbox.com/s/nmaoh83r85vi448/install%20aldryn%20boostrap3.png?dl=0)

or

>go to your control panel to the left menu section and click Manage Addons. From there you can install aldryn bootstrap3 to your project.

[view example](https://www.dropbox.com/s/efz92yjj4m7rpww/install%20bootstrap3.png?dl=0)

***


## How to install it locally on your machine

>This plugin requires Django CMS 3.0 or higher and django filer to be properly installed.

In your projects activate `virtualenv`,

run `pip install aldryn-bootstrap3 `.

Add 'filer' (if it is not already there) and then 'aldryn_bootstrap3' to your INSTALLED_APPS setting.

    INSTALLED_APPS = (
        ...
        'filer',
        'aldryn_bootstrap3',
        ...
    )

Run `manage.py migrate aldryn_bootstrap3`

> [for more info regarding the local setup with aldryn read the docs](http://docs.aldryn.com/en/latest/how-to/local_development.html)