<h1> Instructions on how to run this program. </h1>
<p>Create directory</p>
<p></p>
<p>Move files from this repository to new directory</p>
<p></p>
<p>Open container labs and navigate to your new directory using `cd <directory_name>` </p>
<p></p>
<p>Create the custom php image by using the command `docker build -t custom-php:latest ./images/php` </p>
<p></p>
<p>Create the custom waf image by using the command `docker build -t custom-waf:latest ./images/modsec` </p>
<p></p>
<p>Now, run deploy the lab environment by using the comman `sudo clab deploy -t lab.clab.yaml` </p>
<p></p>
<p>When you are finished with the lab, use the command `sudo clab destroy -t lab.clab.yaml` to end the lab </p>
