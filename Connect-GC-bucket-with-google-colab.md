## Process to connect Google Cloud Storage (for a specific bucket) to Google Colab

Copy these 2 lines in the same cell, run it and connect with google when prompted.
<br>
`from google.colab import auth`
<br>
`auth.authenticate_user()`
<br>
<br>
Copy these 4 lines below in the same cell then run it. Wait for it to download everything.
<br>
`!echo "deb http://packages.cloud.google.com/apt gcsfuse-bionic main" > /etc/apt/sources.list.d/gcsfuse.list`
<br>
`!curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -`
<br>
`!apt -qq update`
<br>
`!apt -qq install gcsfuse `
<br>
<br>
Copy this line and run it. "colab_directory" can be changed to whatever you prefer.
<br>
`!mkdir colab_directory`
<br>
<br>
Copy this line and run it. "foodygs" is the name of the bucket.
<br>
`!gcsfuse --implicit-dirs foodygs colab_direcoty`
<br>
<br>
For the pre trained model, the path to the file can be changed to the one available in Google Cloud.