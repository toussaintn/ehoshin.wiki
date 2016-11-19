**eHoshin** is a one page web application aiming to help companies to improve/start their own hoshin kanri process. eHoshin helps you by allowing your employees to participate to that process in an easy manner and to have a clear overall vision (this last part is still in development).

Jump to: [Browser / Platform Support](#browser--platform-support) - [Installing](#installing) - [Using](#using) - [Modifying](#modifying)


## Browser / Platform Support

+ The use of the web site supports so-called “modern” browsers, which generally means everything _except_ IE10 and older versions. eHoshin is tested against Firefox, Chrome, IE11+. 

+ The development environment has been tested on a Debian and an Arch linux machine.

## Installing

Download the latest version here:

* <https://github.com/toussaintn/eHoshin>

then use the setup script to set the environment development (just for LINUX).

```shell
git clone https://github.com/toussaintn/eHoshin.git eHoshin
cd eHoshin
chmod +x ./setup.sh
./setup.sh
```

To set the production environment, please use your favorite provider.

## Using
**Before** running the application, you have to set a secret key. It is in the *basic settings file*: project_root/eHoshin/settings/base.py.


To develop locally, three different commands are useful:
+ `./run_server.sh` - run the local server for the development mode
+ `npm run watch_js` - to convert the .jsx files in .js in real time
+ `. venv/bin/activate` - set the virtual environment to work on the project

To change the settings used by the server, please use the `DJANGO_SETTINGS_MODULE` variable.
E.g: `export DJANGO_SETTINGS_MODULE="eHoshin.settings.local"`

The different type of settings are defined with different files in the *eHoshin/settings* directory.
Different types already exist but you can create your own ones.
Here is the dependencies between them:

```
base
│   local
└───external
    │   production
```

+ **base** (*to modify*) - set the basics parameters used by all the others
+ **local** - set the local parameters (debug mode, sqlite database...)
+ **external** (*to modify*) - set the parameters for an external development server (debug mode, https...)
+ **production** (*to modify*) - set the parameters for a production server (NOT debug mode...)

## Modifying

The aim of this open source version is to be modified by each company to adapt it to their particular use of case and to to use their own authentication system as well as their own database.

### Database
The database parameter can be fill in in the *external settings*: project_root/eHoshin/settings/external.py

### Authentication system
According to the Django framework, you can create an application (module) to own your code. 
```shell
. venv/bin/activate                        # Set the virtual environment 
python manage.py startapp authentication   # Or any name you want
```

Then set the name in the `AUTHENTICATION_APP` setting variable: project_root/eHoshin/settings/base.py

```shell
AUTHENTICATION_APP = "authentication"
```

You can precise if you authorize new users to sign up with the *eHoshin.settings.base.CAN_SIGNUP* variable.

To do your application, you can have a look in the *users module* which do the job if you don't create your own.
Basically, all the *accounts/** urls will be redirected to your module. Three are used by the core application (Thus you must, at least, implement them):
+ **login** - this view check the authorization of the user, create a token for him and redirect it. It may have a *GET* argument: **next** that you can have with `request.GET.get('next','\')` to know where the redirection has to go.
```python
    # Login view example
    redirection_url = request.GET.get('next','\') # Get the redirection url or '/'

    if request.user.is_authenticated():
        return HttpResponseRedirect(redirection_url)
    else:
        if request.POST:
            username = request.POST['username']
            password = request.POST['password']
            
            # if the user is authenticated
                users.utils.login_user(request, user)
                return HttpResponseRedirect(redirection_url)
        
        return render_to_response('users/login.html', 
                                  { 'next': redirection_url },
                                  RequestContext(request))
```

+ **logout** - this view remove the token in the web site database, 
```python
    # Logout view example
    utils.logout_user(request)
    return HttpResponseRedirect('/')
```
    
+ **signin** - to sign in a new user (can be deactivate in the settings)
```python
    # Signin view example
    redirection_url = request.GET.get('next','\') # Get the redirection url or '/'

    if request.user.is_authenticated():
        return HttpResponseRedirect(redirection_url)

    if request.method == 'POST':
        # Check the form
        # If valid 
            utils.login_user(request, user) # then log in him
            return HttpResponseRedirect(redirection_url)
    else:
        form = forms.UserForm(prefix='user') # Init the form to give as a template

    return render_to_response('users/signup.html',
                              {
                                  'form': form,
                                  'next': redirection_url,
                              },
                              context_instance=RequestContext(request))
```