# bimrocket server configuration

These following are the web.xml initialization parameters that bimrocket-server supports for each service.

In apache tomcat these parameters can be set in the `<TOMCAT_HOME>/conf/Catalina/localhost/bimrocket-server-web.xml` file: 

```  <?xml version="1.0" encoding="UTF-8"?>
  <Context path="/brain4it-server-web">
    <Parameter name="userStore.ldapUrl" value="ldap://dc1.bimdemo.fr" override="false" />
    <Parameter name="userStore.ldapDomain" value="bimdemo.fr" override="false" />
    ...
  </Context>
```

## LDAP connector
* `userStore.ldapUrl`: the LDAP url. Default value: `ldap://dc1.santfeliu.local`
* `userStore.domain`: the LDAP domain. Default value: `santfeliu.local`
* `userStore.searchBase`: the LDAP search base. Default value: `DC=santfeliu,DC=local`

## CloudFS (webdav service)

* `cloudfs.baseProperty`: the Java path property to anchor the cloudfs root directory. Default value: `user.home`
* `cloudfs.baseDirectory`: the cloudfs root directory name. Default value: `cloudfs`. The actual path would be: `${user.home}/cloudfs`
* `cloudfs.directories`: the subdirectories separated by comma to create inside the baseDirectory. Default value: `models,scripts,reports`

## BCF service
* `bcfDao.url`: the OrientDB connection URL. Default value: `remote:localhost/bimdb`
* `bcfDao.username`: the username to connect to OrientDB. Default value: `root`
* `bcfDao.password`: the password to connect to OrientDB. Default value: `bimdb`
* `bcf.mail.createTopic.subject`: the template to create the subject of messages that are sent when a topic is created. Default value: `${project.name}#${index}: ${title} [${priority}]`
* `bcf.mail.createTopic.message`: the template to create the body of messages that are sent when a topic is created. Default value: `${description}`

## Print service (pdf)
* `print.baseProperty`: the Java path property to anchor the print service root directory. Default value: `user.home`
* `print.baseDirectory`: the print service root directory name. Default value: `printsvc`. The actual path would be: `${user.home}/printsvc`

## Mail service
* `mail.smtp.host`: the smtp host name. Default value: `helios`
* `mail.smtp.from`: the email address to send messages from. Default value: `admin@bimrocket.org`
* `mail.smtp.contenttype`: the message content type. Default value: `text/plain;charset=ISO-8859-1`

## Proxy service
* `proxy.validDomains`: the comma separated list of valid domains. Default value: `http://gis.santfeliu.cat/,https://gis.santfeliu.cat/,https://api.openai.com/`
* `proxy.chatgpt.url`: the chatGPT completions API url. Default value: `https://api.openai.com/v1/completions`
* `proxy.chatgpt.authorization`: the chatGPT authorization key. Default value : `your_api_key`








