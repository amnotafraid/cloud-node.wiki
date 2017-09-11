The magic mirror system consists of four pieces of software that work together:
* [mm-server](https://github.com/amnotafraid/cloud-node/wiki/mm-server) - this is a Node API that runs on the Raspberry Pi.  It also serves the magic_mirror Angular 4 app.
* [magic_mirror](https://github.com/amnotafraid/cloud-node/wiki/magic-mirror) - this is an Angular4 application that allows the user to scan a barcode of a product, take a picture and share this information
* [cloud-node](https://github.com/amnotafraid/cloud-node/wiki/cloud-node) - this is a Node API that runs on an AWS EC2 instance.  It also serves the mm_web_server Angular 4 app which is designed to work on the phone.
* mm_web_app - this is an Angular4 application that can sync with the magic mirror using a 4 digit code.  This application allows a user to share photos and go to the Magento2 site.

![magicmirror](https://user-images.githubusercontent.com/1727761/30182363-3175fed8-93dc-11e7-8900-0524de1ae046.jpg)
