XL-Questions is built using multiple frameworks, services and CSS packages:

1. Firebase Firestore Real-time Database (google)

* Firebase is an integral part of this software, as it manages all storage of question data. 
* Connections between the database and clients are one-way in nature, in that all requests are sent by the clients.

2. Twitter Bootstrap 

* Twitter Bootstrap is used in the form elements and buttons to make them look nice.
* Bootstrap is linked to XL-Questions using a CDN

3. SweetAlert alert JS package

* SweetAlert is responsible for the responsive and pretty alerts found in XL-Questions
* SweetAlert is linked to XL-Questions using a CDN and is called using the global var 'swal'.