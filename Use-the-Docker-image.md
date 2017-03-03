CA-Alerts has been deployed into a Docker container. Follow these instructions to run the application from the container.

Dependencies:

* A [Github](https://github.com) account
* [Docker](https://www.docker.com) for your appropriate platform

1.  Git clone `VeryLittleGravitas/CDTADPQ` to a local directory:
    
        $ git clone https://github.com/VeryLittleGravitas/CDTADPQ
        $ cd CDTADPQ

2. Create the Docker image:

        $ docker build -t ca-alerts .

3. Check that the image exists:

        $ docker images

The command should return a list of images and you should see something like:


        REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE  
        ca-alerts           latest              25442027c068        1 minute ago        469 MB


4. Run the Docker image:


        $ docker run ca-alerts


5. Attempt to prevent this from happening:



    00:27:21 system | web.1 started (pid=9)
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [10] [INFO] Starting gunicorn 19.6.0
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [10] [INFO] Listening at: http://0.0.0.0:5000 (10)
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [10] [INFO] Using worker: sync
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [14] [INFO] Booting worker with pid: 14
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [15] [INFO] Booting worker with pid: 15
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [16] [INFO] Booting worker with pid: 16
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [17] [INFO] Booting worker with pid: 17
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [18] [INFO] Booting worker with pid: 18
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [21] [INFO] Booting worker with pid: 21
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [15] [ERROR] Exception in worker process
    00:27:21 web.1  | Traceback (most recent call last):
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:21 web.1  |     worker.init_process()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:21 web.1  |     self.load_wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:21 web.1  |     self.wsgi = self.app.wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:21 web.1  |     self.callable = self.load()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:21 web.1  |     return self.load_wsgiapp()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:21 web.1  |     return util.import_app(self.app_uri)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:21 web.1  |     __import__(module)
    00:27:21 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:21 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:21 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:21 web.1  |     raise KeyError(key) from None
    00:27:21 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [15] [INFO] Worker exiting (pid: 15)
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [22] [INFO] Booting worker with pid: 22
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [14] [ERROR] Exception in worker process
    00:27:21 web.1  | Traceback (most recent call last):
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:21 web.1  |     worker.init_process()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:21 web.1  |     self.load_wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:21 web.1  |     self.wsgi = self.app.wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:21 web.1  |     self.callable = self.load()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:21 web.1  |     return self.load_wsgiapp()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:21 web.1  |     return util.import_app(self.app_uri)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:21 web.1  |     __import__(module)
    00:27:21 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:21 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:21 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:21 web.1  |     raise KeyError(key) from None
    00:27:21 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [14] [INFO] Worker exiting (pid: 14)
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [24] [INFO] Booting worker with pid: 24
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [17] [ERROR] Exception in worker process
    00:27:21 web.1  | Traceback (most recent call last):
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:21 web.1  |     worker.init_process()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:21 web.1  |     self.load_wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:21 web.1  |     self.wsgi = self.app.wsgi()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:21 web.1  |     self.callable = self.load()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:21 web.1  |     return self.load_wsgiapp()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:21 web.1  |     return util.import_app(self.app_uri)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:21 web.1  |     __import__(module)
    00:27:21 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:21 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:21 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:21 web.1  |     raise KeyError(key) from None
    00:27:21 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:21 web.1  | [2017-03-03 00:27:21 +0000] [17] [INFO] Worker exiting (pid: 17)
    00:27:21 web.1  | Traceback (most recent call last):
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 196, in run
    00:27:21 web.1  |     self.sleep()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 346, in sleep
    00:27:21 web.1  |     ready = select.select([self.PIPE[0]], [], [], 1.0)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 231, in handle_chld
    00:27:21 web.1  |     self.reap_workers()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 506, in reap_workers
    00:27:21 web.1  |     raise HaltServer(reason, self.WORKER_BOOT_ERROR)
    00:27:21 web.1  | gunicorn.errors.HaltServer: <HaltServer 'Worker failed to boot.' 3>
    00:27:21 web.1  | 
    00:27:21 web.1  | During handling of the above exception, another exception occurred:
    00:27:21 web.1  | 
    00:27:21 web.1  | Traceback (most recent call last):
    00:27:21 web.1  |   File "/usr/local/bin/gunicorn", line 11, in <module>
    00:27:21 web.1  |     sys.exit(run())
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 74, in run
    00:27:21 web.1  |     WSGIApplication("%(prog)s [OPTIONS] [APP_MODULE]").run()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 192, in run
    00:27:21 web.1  |     super(Application, self).run()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 72, in run
    00:27:21 web.1  |     Arbiter(self).run()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 218, in run
    00:27:21 web.1  |     self.halt(reason=inst.reason, exit_status=inst.exit_status)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 331, in halt
    00:27:21 web.1  |     self.stop()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 381, in stop
    00:27:21 web.1  |     time.sleep(0.1)
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 231, in handle_chld
    00:27:21 web.1  |     self.reap_workers()
    00:27:21 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 506, in reap_workers
    00:27:21 web.1  |     raise HaltServer(reason, self.WORKER_BOOT_ERROR)
    00:27:21 web.1  | gunicorn.errors.HaltServer: <HaltServer 'Worker failed to boot.' 3>
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [16] [ERROR] Exception in worker process
    00:27:22 web.1  | Traceback (most recent call last):
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:22 web.1  |     worker.init_process()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:22 web.1  |     self.load_wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:22 web.1  |     self.wsgi = self.app.wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:22 web.1  |     self.callable = self.load()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:22 web.1  |     return self.load_wsgiapp()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:22 web.1  |     return util.import_app(self.app_uri)
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:22 web.1  |     __import__(module)
    00:27:22 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:22 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:22 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:22 web.1  |     raise KeyError(key) from None
    00:27:22 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [16] [INFO] Worker exiting (pid: 16)
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [22] [ERROR] Exception in worker process
    00:27:22 web.1  | Traceback (most recent call last):
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:22 web.1  |     worker.init_process()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:22 web.1  |     self.load_wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:22 web.1  |     self.wsgi = self.app.wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:22 web.1  |     self.callable = self.load()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:22 web.1  |     return self.load_wsgiapp()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:22 web.1  |     return util.import_app(self.app_uri)
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:22 web.1  |     __import__(module)
    00:27:22 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:22 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:22 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:22 web.1  |     raise KeyError(key) from None
    00:27:22 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [22] [INFO] Worker exiting (pid: 22)
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [21] [ERROR] Exception in worker process
    00:27:22 web.1  | Traceback (most recent call last):
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:22 web.1  |     worker.init_process()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:22 web.1  |     self.load_wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:22 web.1  |     self.wsgi = self.app.wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:22 web.1  |     self.callable = self.load()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:22 web.1  |     return self.load_wsgiapp()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:22 web.1  |     return util.import_app(self.app_uri)
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:22 web.1  |     __import__(module)
    00:27:22 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:22 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:22 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:22 web.1  |     raise KeyError(key) from None
    00:27:22 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [21] [INFO] Worker exiting (pid: 21)
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [24] [ERROR] Exception in worker process
    00:27:22 web.1  | Traceback (most recent call last):
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:22 web.1  |     worker.init_process()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:22 web.1  |     self.load_wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:22 web.1  |     self.wsgi = self.app.wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:22 web.1  |     self.callable = self.load()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:22 web.1  |     return self.load_wsgiapp()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:22 web.1  |     return util.import_app(self.app_uri)
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:22 web.1  |     __import__(module)
    00:27:22 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:22 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:22 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:22 web.1  |     raise KeyError(key) from None
    00:27:22 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [24] [INFO] Worker exiting (pid: 24)
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [18] [ERROR] Exception in worker process
    00:27:22 web.1  | Traceback (most recent call last):
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/arbiter.py", line 557, in spawn_worker
    00:27:22 web.1  |     worker.init_process()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 126, in init_process
    00:27:22 web.1  |     self.load_wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/workers/base.py", line 136, in load_wsgi
    00:27:22 web.1  |     self.wsgi = self.app.wsgi()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/base.py", line 67, in wsgi
    00:27:22 web.1  |     self.callable = self.load()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 65, in load
    00:27:22 web.1  |     return self.load_wsgiapp()
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/app/wsgiapp.py", line 52, in load_wsgiapp
    00:27:22 web.1  |     return util.import_app(self.app_uri)
    00:27:22 web.1  |   File "/usr/local/lib/python3.4/dist-packages/gunicorn/util.py", line 357, in import_app
    00:27:22 web.1  |     __import__(module)
    00:27:22 web.1  |   File "/CDTADPQ/web/__init__.py", line 40, in <module>
    00:27:22 web.1  |     app.secret_key = os.environ['FLASK_SECRET_KEY']
    00:27:22 web.1  |   File "/usr/lib/python3.4/os.py", line 633, in __getitem__
    00:27:22 web.1  |     raise KeyError(key) from None
    00:27:22 web.1  | KeyError: 'FLASK_SECRET_KEY'
    00:27:22 web.1  | [2017-03-03 00:27:22 +0000] [18] [INFO] Worker exiting (pid: 18)
    00:27:22 system | web.1 stopped (rc=1)