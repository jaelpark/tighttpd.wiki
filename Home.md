## Building
Only Linux on x86_64 is officially supported. To build the server, follow the instructions below.

1. Install or build the required dependencies:

	- python 3.4 (or more recent)
	- boost-python
	- intel-tbb (tbb, tbbmalloc)
	- git
	- cmake

    **arch**:

    ```sh
    $ sudo pacman -S git cmake boost intel-tbb
    ```

    **fedora 25**:

    ```sh
    $ sudo dnf install gcc-c++ cmake boost boost-python3 boost-python3-devel tbb tbb-devel python3 python3-devel
    ```

    **ubuntu 16.04 LTS**:

    ```sh
    $ sudo apt-get install git cmake libboost-python-dev libtbb2 libtbb-dev python3-dev
    ```

2. Clone the repository:

    ```sh
    $ git clone https://github.com/jaelpark/tighttpd.git
    $ cd tighttpd
    ```

3. Create a build directory. For example:

    ```sh
    $ mkdir build-release
    $ cd build-release
    ```

4. This project uses Cmake to configure itself. Assuming that the build location was created as above, a default configuration can be prepared by typing

    ```sh
    $ cmake ..
    ```
    Given no additional options, a minimal single-threaded version will be built. To enable the experimental multithreading,
one can type

    ```sh
    $ cmake -DUSE_MT=ON ..
    ```
    Note that the multithreading currently brings little to no benefit due to only one supported global python context.

5. Build the project by typing

    ```sh
    $ make -j
    ```

## Features
Current set of features consists of
- A necessary subset of HTTP/1.1 features
- Concurrent HEAD, GET and POST requests
- CGI/1.1 interface
- Persistent connections
- Request pipelining
- Conditional requests
- Directory listing and index pages
- Automatic generation of relevant error pages
- Automatic 303 referring on suitable conditions (/dir -> /dir/)
- Request specific conditional configurations

## Usage
Server configuration is done using a python script. After successfully hosting a server, a user defined subroutine is executed for each incoming HTTP request. This allows for detailed access and response configuration based on the client's identity and request parameters.

The general structure of the configuration script is as follows:

```python
#import the server module
import tighttpd

#client class
class Client(tighttpd.httpClient):
	def setup(self): #run for each HTTP request
		#... client setup

#server class
class Server(tighttpd.httpServer):
	def setup(self): #run once at the startup
		#... server setup

	def accept(self): #run for each new connection
		return Client(); #create a client instance

s = Server(); #create the server class instance
tighttpd.create(s); #initialize the server based on this configuration
```

On server class 'setup()', one may define the server specific parameters, such as the listening port, name and possibly in the future additional options such as whether to use TLS etc. On 'accept()', a client instance should be created and returned for a new connection. The actual client configuration is handled in a client class and its corresponding 'setup()' run for each new request (one or more on persistent connections). The configuration includes the root directory, mimetype, CGI binaries, index/listing options and such. Request details and parameters are provided as class properties. Complete listing of possible options will be given next.

Configuration variables:

Property | Type | Description | Default
--- | --- | --- | ---
port | int,*rw* | Server listen port number. | 8080
name | str,*rw* | Name of the service given in automatically generated pages. | tighttpd
root | str,*rw* | www root directory corresponding the '/' location. | *cwd*
resource | str,*rw* | Path to the requested resource, relative to root directory. May be altered for silent redirects. | `client defined`
mimetype | str,*rw* | Mimetype that will be given to the client. | application/octet-stream
deny | bool,*rw* | Deny the access (HTTP 403) | False
cgi | bool,*rw* | If enabled, a separately defined CGI binary will be executed for this particular request. | False
cgibin | str,*rw* | Name of the CGI/1.1 binary. | `undefined`
cgiarg | str,*rw* | Arguments to be provided for the CGI binary. This may include the name of the resource, if necessary. At the very least the name of the executable should be included. | `undefined`
index | bool,*rw* | Locate the index file (index.html etc), if the request URI points to a directory. | False
indexfile | str,*rw* | Name of the directory index file. Requires compile option USE_CUSTOMDIRINDEX=ON, otherwise a predefined priority list will be used. | index.html
listing | bool,*rw* | Send directory listing, if no valid index file was found. | False
host | str,*r* | Host given by the client. | `client defined`
uri | str,*r* | Original, encoded request URI. | `client defined`
referer | str,*r* | Referer given by the client. | `client defined`
address | str,*r* | Client IP address. | `client defined`
accept | str,*r* | Client accepted media ranges and parameters. | `client defined`
accept_encoding | str,*r* | Client accepted encoding. | `client defined`
accept_language | str,*r* | Client accepted language ranges. | `client defined`

Inside the configuration script, one or more servers may be defined and hosted. For each class, at least one class instance must be created. This instance is then given to tighttpd.create(), which will handle the hosting.

To run the server with a specific configuration, type

```sh
$ ./tighttpd <config.py>
```

Changes in the config require the server to be restarted.

## Examples
Minimal server setup, serving html pages and images. Directory listing will be enabled for /files/* URI. Dot segments and encoding are automatically parsed before any configuration.

```python
import tighttpd
import os

#dictionary for the mimetypes
mimetypes = {
	#common text
	".html":"text/html",
	".htm":"text/html",
	".css":"text/css",
	".js":"application/x-javascript",
	".txt":"text/plain",
	#common images
	".png":"image/png",
	".jpg":"image/jpeg",
	".jpeg":"image/jpeg",
	".gif":"image/gif"
	#add common archives, etc.
	#...
};

class Client(tighttpd.httpClient):
	def setup(self):
		name,ext = os.path.splitext(self.resource);
		if ext == "":
			#Assume html for directories (index pages). Suppose that there are no extensionless files. Alternatively,
			#one could check this with os.path.isdir(), for example. There's no built-in property to indicate the resource
			#being a directory, since due to some considerations this check is performed only after the configuration.
			self.mimetype = "text/html";
		else:
			#determine the mimetype based on the file extension
			mimetype = mimetypes.get(ext);
			self.mimetype = mimetype if (mimetype is not None) else "application/octet-stream";

		self.root = "/home/user/www/"; #document root might be altered according to self.host or something
		self.index = True; #enable index files

		if self.resource[:7] == "/files/":
			self.listing = True; #enable listing for /files/ and all the subdirectories.

		print(self.uri); #log the request

class Server(tighttpd.httpServer):
	def setup(self):
		self.port = 8080;
		self.name = "localhost:"+str(self.port);

	def accept(self):
		return Client(); #Upon accepting a new connection, create a configuration class instance for this client

s = Server();
tighttpd.create(s); #create the server instance
```

Another configuration, handling PHP scripts. Some of the response headers (such as the Content-Type for mimetype) can be set directly by PHP.
Even the response code can be altered, by emitting a 'Status' header, which the server checks afterwards.

```python
import tighttpd
import os

mimetypes = {
	#common text
	".html":"text/html",
	".htm":"text/html",
	".shtml":"text/html",
	".css":"text/css",
	".js":"application/x-javascript",
	".txt":"text/plain",
	#common images
	".png":"image/png",
	".jpg":"image/jpeg",
	".jpeg":"image/jpeg",
	".gif":"image/gif"
	#add common archives, etc.
	#...
};

class Client(tighttpd.httpClient):
	def setup(self):
		self.root = "/home/user/www/";
		self.index = True;

		self.cgibin = "/usr/bin/php-cgi";
		self.cgiarg = "php-cgi"; #For PHP the name of the cgi script will be given by SCRIPT_FILENAME environment variable.

		name,ext = os.path.splitext(self.resource);
		if ext == "":
			self.mimetype = "text/html"; #will be ignored for cgi scripts

			if os.path.isfile(self.root+self.resource+"/index.php"):
				self.cgi = True;
		else:
			mimetype = mimetypes.get(ext);
			self.mimetype = mimetype if (mimetype is not None) else "application/octet-stream";

			if ext == ".php":
				#Enable cgi for .php extensions. Note that this does not handle index.php for path
				#requests. This is handled above by manually checking if such index file exists.
				self.cgi = True;

class Server(tighttpd.httpServer):
	def setup(self):
		self.port = 8080;
		self.name = "localhost:"+str(self.port);
		self.tls = False;

	def accept(self):
		return Client();

s = Server();
tighttpd.create(s);
```
