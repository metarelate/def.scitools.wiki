== Deployment process ==

# obtain a linux host linked to a domain 
# obtain a certificate for secure connections to this domain
# build the java project, using:
## <code>mvn clean package -Dmaven.test.skip=true</code>
# build the SOURCE tarball, containing the contents of rpm/SOURCES/scitcf-x
## <code>tar -cvhf rpm/SOURCES/registry-core-tt-acv-{x}.tar.gz rpm/SOURCES/scitcf-x</code>
# build the scitcf rpm
## <code>rpmbuild -bb rpm/SPECS/scitcf-{x}.x86_64.spec</code>
# register the new application at https://console.developers.google.com/project
# create an oauth file on the host [[OAuth]] at:
## /opt/oauth/oauth.conf
# deploy the new scitcf-{x} RPM
## configure nginx to enable https and pass through to tomcat [[nginx]]