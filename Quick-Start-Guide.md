OpenAM Getting Started 
>https://doc.openidentityplatform.org/openam/getting-started/ ([pdf](https://github.com/OpenIdentityPlatform/OpenAM/wiki/asciidoc/pdf/Getting_Started_With_OpenAM.pdf))

OpenAM 13.5 Getting Started 
>https://github.com/OpenIdentityPlatform/OpenAM/wiki/old/OpenAM-13.5-Getting-Started.pdf

## Preparations
### Install Docker
Install Docker for your platform, if you did not do this before, from https://docs.docker.com/install/#supported-platforms.

### Prepare Hosts File

First, you need to add to your _hosts_ file the local IP and FQDN mappings.
_openam.example.org_ - for OpenAm and _example.org_ for Apache Http Server.
Your hosts file should contain the following line:

```bash
127.0.0.1    openam.example.org example.org
```
To add the above line to the hosts file on Windows:
1.	Press the Windows key.
2.	Type Notepad in the search field.
3.	In the search results, right-click Notepad and select Run as administrator.
4.	From Notepad, open the following file: c:\Windows\System32\Drivers\etc\hosts.
5.	Make the necessary changes to the file.
6.	Select File > Save to save your changes


## OpenAM Configuration

### Running OpenAM Image

Create Docker network for OpenAM
```bash
docker network create openam-quickstart
```

Run OpenAM image
```bash
docker run -h openam.example.org -p 8080:8080 --network openam-quickstart --name openam openidentityplatform/openam
```
Change the name in the above command if you run into errors saying the container is already in use.

### Basic OpenAM Setup
Open your browser, goto url http://openam.example.org:8080/openam.
![OpenAM Configuration Start](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-conf-start.png)

Click __Create Default Configuration__.

![OpenAM License Agreement](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-conf-license.png)

Accept License Agreement

![OpenAM Set Passwords](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-conf-passwords.png)

Set password for default admin user and policy agent

Press __Create Configuration__.
After configuration successfully created, press __Proceed to Login__ or open http://openam.example.com:8080/openam/console link in browser.


### Policy Configuration

![OpenAM Console Realm](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-realm.png)

In administration console select realm, then go to __Authorization -> Policy Sets__, select __Default Policy Set__ and add new Policy

Set Policy Name as you wish, Resource Type set URL, and add new Resource _\*://example.org:*/\*_ and click __Create__ to save new policy.

![OpenAM Console New Policy](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-newpolicy.png)

On new policy settings select Actions tab and add two actions __GET__ and __POST__

![OpenAM Policy Actions](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-policy-actions.png)

Then select Subjects tab and set type to __Authenticated Users__

![OpenAM Policy Subjects](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-policy-subjects.png)

Click __Save Changes__ to save your policy

### Agent Configuration

Then, in left menu, go to  __Applications -> Web Agents__ and create new Agent

![OpenAM Web Agents](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-webagents.png)

Set name as you wish, for example `apache_agent`, set agent password.

![OpenAM Create Web Agent](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/openam-console-webagents-create.png)

Server URL set http://openam.example.org:8080/openam

Agent URL set http://example.org:80

Click __Create__ to save new Web Agent

Click __General__ tab to return to main menu.

### Cookie Domain Configuration

Navigate to __Configure -> Global Services -> Platform -> Cookie Domain__.

Set cookie domain to _.example.org_, save your settings.


## Apache HTTP Server Configuration
Create Dockerfile in your  _/home/user/openam-quickstart/apache/_ folder with following content

```dockerfile
FROM httpd:2.4.34

ENV PA_PASSWORD password

RUN echo "deb [trusted=yes] http://archive.kernel.org/debian-archive/debian/ jessie main" >> /etc/apt/sources.list

RUN apt-get update || true

RUN apt-get install -y curl unzip

RUN curl -L -o /tmp/Apache_v24_Linux_64bit_4.1.1.zip https://github.com/OpenIdentityPlatform/OpenAM-Web-Agents/releases/download/4.1.1/Apache_v24_Linux_64bit_4.1.1.zip

RUN unzip /tmp/Apache_v24_Linux_64bit_4.1.1.zip -d /usr/

RUN rm /tmp/Apache_v24_Linux_64bit_4.1.1.zip

RUN echo $PA_PASSWORD > /tmp/pwd.txt

RUN cat /tmp/pwd.txt

RUN cat /etc/issue

RUN /usr/web_agents/apache24_agent/bin/agentadmin --s "/usr/local/apache2/conf/httpd.conf" "http://openam.example.org:8080/openam" "http://example.org:80" "/" "apache_agent" "/tmp/pwd.txt" --acceptLicence --changeOwner
```

Set ENV PA_PASSWORD as you previously set for your WebAgent in OpenAm


Build Apache Docker image

```bash
docker build --network=host -t apache_agent -f /home/user/openam-quickstart/apache/Dockerfile /home/user/openam-quickstart/apache/
```

And then run image
```bash
docker run -it --name apache_agent -p 80:80 -h example.org --shm-size 2G --network openam-quickstart  apache_agent
```
Change apache_agent to httpd in the above command.
apache_agent is not available on docker hub.

Open in browser link http://example.org, and you will be redirected to OpenAM Authentication. After authentication you should see default Apache HTTP Server page
![Apache Default Page](https://raw.githubusercontent.com/wiki/OpenIdentityPlatform/OpenAM/images/quickstart/apache-default.png)
