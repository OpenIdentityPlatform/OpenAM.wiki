## Preparations
### Install Docker
Install Docker for your platform, if you did not do this before, from https://docs.docker.com/install/#supported-platforms.

### Prepare Hosts File

At first you need to add your to your _hosts_ file aliases
_openam.example.com_ - for OpenAm and _example.com_ for Apache Http Server.
Your hosts file should contain following line:

```
127.0.0.1    localhost openam.example.com www.example.com
```

## OpenAM Configuration

### Running OpenAM Image

Download lantest Docker file form [releases page]( https://github.com/OpenIdentityPlatform/OpenAM/releases) to openam folder. For example, /home/user/docker-quickstart/openam.
Build OpenAM Docker Image executing following command:
```sh
docker build -t openam -f Dockerfile-OpenAM /home/user/openam-quickstart/openam/Dockerfile /home/user/openam-quickstart/openam/
```

Then run OpenAM image
```sh
docker run -it --name openam -p 8080:8080 -h openam.example.com -v /home/user/openam-quickstart/openam/openamconf:/root/openam openam
```

So, your OpenAM will store its configuration in _/home/user/docker-quickstart/openam/openamconf_ and you'll do not need to configure OpenAM after container restart.

### Basic OpenAM Setup
Open your browser, goto url http://openam.example.com:8080/openam.
![OpenAM Configuration Start](images/quickstart/openam-conf-start.png)

Click __Create Default Configuration__.

![OpenAM License Agreement](images/quickstart/openam-conf-license.png)

Accept License Agreement

![OpenAM Set Passwords](images/quickstart/openam-conf-passwords.png)

Set password for default admin user and policy agent

Press __Create Configuration__.
After configuration successfully created, press __Proceed to Login__ or open http://openam.example.com:8080/openam/console link in browser.


### Policy Configuration

![OpenAM Console Realm](images/quickstart/openam-console-realm.png)

In administration console select realm, then go to __Authorization -> Policy Sets__, select __Default Policy Set__ and add new Policy

Set Policy Name as you wish, Resource Type set URL, and add new Resource _\*://example:com/*?*_ and click __Create__ to save new policy.

![OpenAM Console New Policy](images/quickstart/openam-console-newpolicy.png)

On new policy settings select Actions tab and add two actions __GET__ and __POST__

![OpenAM Policy Actions](images/quickstart/openam-console-policy-actions.png)

Then select Subjects tab and set type to __Authenticated Users__

![OpenAM Policy Subjects](images/quickstart/openam-console-policy-subjects.png)

Click __Save Changes__ to save your policy

### Agent Configuration

Then, in left menu, go to  __Applications -> Web Agents__ and create new Agent

![OpenAM Web Agents](images/quickstart/openam-console-webagents.png)

Set name as you wish, for example WebAgent, set agent password.

![OpenAM Create Web Agent](images/quickstart/openam-console-webagents-create.png)

Server URL set http://openam.example.com:8080/openam

Agent URL set http://example.com:80

Click __Create__ to save new Web Agent

Click __General__ tab to return to main menu.

### Cookie Domain Configuration

Navigate to __Configure -> Global Services -> Platform -> Cookie Domain__.

Set cookie domain to _.example.com_, save your settings.


## Apache HTTP Server Configuration
Create Dockerfile in your  _/home/user/openam-quickstart/apache/_ folder with following content

```dockerfile
FROM httpd:2.4

ENV PA_PASSWORD password

RUN apt-get update && apt-get install -y wget unzip

RUN wget --show-progress --progress=bar:force:noscroll --quiet --output-document=/tmp/Apache_v24_Linux_64bit_4.1.1.zip https://github.com/OpenIdentityPlatform/OpenAM-Web-Agents/releases/download/4.1.1/Apache_v24_Linux_64bit_4.1.1.zip

RUN unzip /tmp/Apache_v24_Linux_64bit_4.1.1.zip -d /usr/

RUN rm /tmp/Apache_v24_Linux_64bit_4.1.1.zip

RUN echo $PA_PASSWORD > /tmp/pwd.txt

RUN cat /tmp/pwd.txt

RUN /usr/web_agents/apache24_agent/bin/agentadmin --s "/usr/local/apache2/conf/httpd.conf" "http://openam.example.com:8080/openam" "http://example.com:80" "/" "apache_agent" "/tmp/pwd.txt" --acceptLicence --changeOwner
```

Set ENV PA_PASSWORD as you previously set for your WebAgent in OpenMm


Build Apache Docker image

```sh
docker build -t apache_agent -f /home/user/openam-quickstart/apache/Dockerfile /home/user/openam-quickstart/apache/
```

And then run image
```sh
docker run -it --name apache_agent -p 80:80 -h example.com --shm-size 2G --link=openam  apache_agent
```

Open in browser link http://example.com, and you will be redirected to OpenAM Authentication. After authentication you should see default Apache HTTP Server page
![Apache Default Page](images/quickstart/apache-default.png)
