Install [Java 8](https://stackoverflow.com/questions/24342886/how-to-install-java-8-on-mac#answer-28635465) via Brew:

```bash
brew tap caskroom/versions
brew cask install java8
```

Get access to the Hybris [source files](https://wipro365.sharepoint.com/sites/HPEITE-Commerce/_layouts/15/AccessDenied.aspx?Source=https%3A%2F%2Fwipro365%2Esharepoint%2Ecom%2Fsites%2FHPEITE-Commerce%2FShared%20Documents%2FForms%2FAllItems%2Easpx%3Fslrid%3Dea93639e%252Df0c2%252D5000%252D74c2%252D55dbd9039f97%26RootFolder%3D%252Fsites%252FHPEITE%252DCommerce%252FShared%2520Documents%252FSoftwares%26FolderCTID%3D0x01200041FF362144AFA841ABFFA609C5CE95C8&correlation=2ca0639e-30d4-5000-d9a4-b480963f80cc&Type=list&name=ec36d7dc-c85e-440d-9662-76591ae2fce6) by following the link and requesting access. You should ping in the HPE Slack channel that you need access to expedite the process.

1. Unzip the source files (this might take a while).
1. navigate to `installer` in a terminal
1. Run `export JAVA_HOME=/Library/Java/Home`
1. Run `./install.sh -r b2c_b2b_acc`
1. Run `./install.sh -r b2c_b2b_acc initialize` to run all pre-configuration (this may take up to 1 hour)
1. Run `./install.sh -r b2c_b2b_acc start` (note that it will print 0% executing but is ready as soon as the server message prints in about 1 min).
1. Visit http://localhost:9002 and login via username `admin` with password `nimda`
    1. Visit http://localhost:9002/productcockpit to edit CMS content
    1. Visit http://localhost:9002/smartedit to adjust the layout

# Resource
* Installation video https://www.udemy.com/introduction-to-sap-hybris/learn/v4/t/lecture/8211158?start=0