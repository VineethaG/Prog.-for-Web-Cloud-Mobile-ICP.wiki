<html>
<body>
<h2>Part 1: Step Counter App</h2>
<p>A device that counts steps of a person. It detects the motion of person’s hands or hips.</p>
<p>It will use the Accelerometer sensor to calculate the steps covered.</p>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/interface.png"/>
<p>StepListener interface will listen to alerts about steps. </p>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/filter.png"/>
<p> filter out values that has close approximation to steps.</p>
<p>Create a step detector class which accepts updates from accelerometer sensor.</p>
<p>Create MainActivity from where we are recording starts and show the result to user.</p>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/starStop.png" />
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/pic1.jpeg"/>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/pic2.jpeg"/>
<p>On clicking start count, number of steps will be detected on hands and hips movement of a person and on clicking stop count it will stops counting.</p>
<br><br>
<h2>Part 2: Facial Feature Recognition</h2>
<p>Created an application which recognizes the emotion and age of a person using Kairos API.</p>
<p>App ID: f6e6154f</p>
<p>Key: 9190b138edea6dec064c7d53481769f0</p>
<p>On clicking take picture, picture can be captured</p>
<p>Added dependencies to access and take the picture <b>implementation 'com.ibm.watson.developer_cloud:android-sdk:0.4.2'</b></p><br>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/kairos%20API.png"/><br><br><br>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/Screenshot_20180425-232452.jpg"/>
<br>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/Screenshot_20180425-232737.jpg"/><br>
<img src="https://github.com/VineethaG/Prog.-for-Web-Cloud-Mobile-ICP/blob/master/Mobile_lab_2/pics/Screenshot_20180425-233233.jpg"><br>
</body>
</html>