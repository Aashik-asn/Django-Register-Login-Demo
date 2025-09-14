<h1>Register and Login with PostgreSQL (Travello Template)</h1>

<p>
  This project is built for learning purposes. It demonstrates how to create a <b>Register</b> and <b>Login</b> system using <b>Django</b> with a PostgreSQL database, styled with the <b>Travello template</b>.
</p>

<hr>

<h2>Setup Instructions</h2>

<pre>
pip install virtualenvwrapper-win
mkvirtualenv myenv
myenv\Scripts\activate
pip install Django
django-admin startproject projectname
python manage.py startapp travello
</pre>

<p><b>Note:</b> Keep the <code>.env</code> file inside the project folder.</p>

<hr>

<h2>Settings Configuration</h2>

<p>In <code>settings.py</code>, add:</p>

<pre>
TEMPLATES = ['DIRS':[os.path.join(BASE_DIR,'Templates')]]
INSTALLED_APPS = ['travello.apps.TravelloConfig']
</pre>

<hr>

<h2>Database Connectivity</h2>

<pre>
pip install psycopg2
pip install pillow
</pre>

<p>When you add models, run:</p>

<pre>
python manage.py makemigrations
python manage.py sqlmigrate travello 0001
python manage.py migrate
</pre>

<hr>

<h2>Create Admin User</h2>

<pre>
python manage.py createsuperuser
</pre>

<hr>

<h2>Admin Configuration</h2>

<p>In <code>admin.py</code>:</p>

<pre>
from .models import Destination
admin.site.register(Destination)
</pre>

<hr>

<h2>Media Files Setup</h2>

<p>In <code>settings.py</code>:</p>

<pre>
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
</pre>

<p>In <code>urls.py</code>:</p>

<pre>
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = urlpatterns + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
</pre>

<hr>

<h2>Reference Video</h2>
<p>Follow along with this tutorial starting from 2:23:  
<a href="https://youtu.be/OTmQOjsl0eg?si=JBOVB2V2LgIlrgKM">https://youtu.be/OTmQOjsl0eg?si=JBOVB2V2LgIlrgKM</a></p>
