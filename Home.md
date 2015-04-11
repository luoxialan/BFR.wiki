## BRF

### Environment
Linux Ubuntu 64 bit <br>
Hadoop <BR>
jdk

### Dataset
Yelp dataset: https://www.yelp.com/dataset_challenge/dataset
<pre>wget https://www.dropbox.com/s/6vkyx2zj0fxyhgc/yelp_dataset_challenge_academic_dataset.tar</pre>

### Cloud Computing Environment
Using Amazon Web Services(AWS) for cloud computing. <br>
Using hadoop running on Amazon EC2 to carry out the major computation of this project

### Hadoop Setup
1. Create Micro Instance on EC2 <br>
Login to AWS (http://aws.amazon.com/) and go to the management console <br>
Click EC2 and enter the EC2 dashboard <br>
On the right top corner, select Asia Pacific (Singapore). This will create instance in Singapore. (much faster connection to Hong Kong than other region) <br>
Click the Launch Instance button and you will see the create instance wizard <br>
Select Quick Launch Wizard <br>
Give your server a name, create a key, download the key and select Ubuntu Server 14.04 LTS image <br>
Click next and click edit details to review all your settings and save the settings <br>
Click Launch to launch the instance <br>
Click Close and return to the EC2 dashboard. It will takes several minutes for the instances to be provisioned.

2. Connect to the instance <br>
<pre>
cd to_where_yourkey_resides <br>
chmod 400 youkey.pem <br>
ssh –i youkey.pem ubuntu@your_instance_ip
</pre>
Example
<pre>
cd /home/luoxialan/workspace <br>
chmod 400 hadoopServer.pem <br>
ssh -i hadoopServer.pem ubuntu@52.74.143.86 <br>
</pre>

3. Install Hadoop on the instance <br>
To install Hadoop on the micro instance, you need to install oracle jdk 6
<pre>
sudo add-apt-repository ppa:webupd8team/java <br>
sudo apt-get update <br>
sudo apt-get install oracle-java6-installer <br>
sudo update-java-alternatives -s java-6-oracle <br>
sudo apt-get install oracle-java6-set-default <br>
</pre>
Now we will install hadoop in our instance
First create dedicated user and group for hadoop
<pre>
sudo addgroup hadoop <br>
sudo adduser --ingroup hadoop hduser <br>
</pre>
Create SSH key for password-free login
<pre>
su - hduser
ssh-keygen -t rsa -P "" <br>
# now add the new key to authorized keys for password-free authentication <br>
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys <br>
</pre>
Now try connection
<pre>
ssh localhost <br>
# you should be able to login without typing a password <br>
# to exit, press CTL+D <br>
</pre>
Installing Hadoop
<pre>
# Create a folder to hold hadoop and extract the content <br>
cd /usr/local<br>
# Change to root permission<br>
sudo su<br>
# Download hadoop
wget http://mirror.nus.edu.sg/apache/hadoop/common/hadoop-1.2.1/hadoop-1.2.1.tar.gz<br>
# Extract it<br>
tar -xzvf hadoop-1.2.1.tar.gz<br>
mv hadoop-1.2.1 hadoop<br>
# Change owner of hadoop<br>
chown -R hduser:hadoop hadoop<br>
# You can remove the tar.gz file now<br>
rm hadoop-1.2.1.tar.gz<br>
</pre>
Update .bashrc
<pre>
# use your editor of choice, edit ~/.bashrc of hduser<br>
su - hduser<br>
vim ~/.bashrc 
</pre>
Add the following content to the end of the file
<pre>
# Set Hadoop-related environment variables  <br>
export HADOOP_PREFIX=/usr/local/hadoop <br>
# Set JAVA_HOME (we will also configure JAVA_HOME directly for Hadoop later on) <br>
export JAVA_HOME=/usr/lib/jvm/java-6-sun <br>
# Some convenient aliases and functions for running Hadoop-related commands <br>
unalias fs &> /dev/null <br>
alias fs="hadoop fs"  <br>
unalias hls &> /dev/null <br>
alias hls="fs -ls" <br>
# Add Hadoop bin/ directory to PATH <br> 
export PATH=$PATH:$HADOOP_PREFIX/bin <br>
</pre>
Execute .bashrc
<pre>source ~/.bashrc</pre>
<br>
Configure Hadoop <br>
We will now configure a single-node hadoop, assume you are logged in as hadoopuser
<pre>
# change to /usr/local/hadoop/conf, where most configuration file resides <br>
cd /usr/local/hadoop/conf <br>
# change hadoop-env.sh, we need to tell hadoop where java is <br>
vim hadoop-env.sh <br>
# add the following lines to the file <br>
export JAVA_HOME=/usr/lib/jvm/java-6-oracle <br>
export HADOOP_CLASSPATH=/usr/local/hadoop <br>
</pre>
Create a temporary directory for hadoop
<pre>
# changed back to user ubuntu by CTL+D if you have not done so <br>
sudo mkdir -p /app/hadoop/tmp  <br>
sudo chown hduser:hadoop /app/hadoop/tmp <br>
# ...and if you want to tighten up security, chmod from 755 to 750... <br>
sudo chmod 750 /app/hadoop/tmp <br>
</pre>
Put the following content between the &lt;configuration>...&lt;/configuration> tag in the respective files
<pre>
# change to user hduser by typing “su – hduser” <br>
# change current directory to /usr/local/hadoop/conf <br>
# core-site.xml <br>
&lt;property> <br>
  &lt;name>hadoop.tmp.dir&lt;/name><br>
  &lt;value>/app/hadoop/tmp&lt;/value> <br>
  &lt;description>A base for other temporary directories.&lt;/description> <br>
&lt;/property><br>
&lt;property><br>
  &lt;name>fs.default.name&lt;/name><br>
  &lt;value>hdfs://localhost:54310&lt;/value><br>
  &lt;description>The name of the default file system.  A URI whose<br>
  scheme and authority determine the FileSystem implementation.  The<br>
  uri's scheme determines the config property (fs.SCHEME.impl) naming<br>
  the FileSystem implementation class.  The uri's authority is used to<br>
  determine the host, port, etc. for a filesystem.&lt;/description><br>
&lt;/property><br>
</pre>
<pre>
# mapred-site.xml <br>
&lt;property><br>
  &lt;name>mapred.job.tracker&lt;/name><br>
  &lt;value>localhost:54311&lt;/value><br>
  &lt;description>The host and port that the MapReduce job tracker runs<br>
  at.  If "local", then jobs are run in-process as a single map<br>
  and reduce task.<br>
  &lt;/description><br>
&lt;/property><br>
</pre>
<pre>
# hdfs-site.xml <br>
&lt;property><br>
  &lt;name>dfs.replication&lt;/name><br>
  &lt;value>1&lt;/value><br>
  &lt;description>Default block replication.<br>
  The actual number of replications can be specified when the file is created.<br>
  The default is used if replication is not specified in create time.<br>
  &lt;/description><br>
&lt;/property><br>
</pre>
Now format the HDFS
<pre>Now format the HDFS</pre>
Now you can start hadoop
<pre>
start-all.sh<br>
jps
</pre>
You can stop Hadoop by typing the following command
<pre>
stop-all.sh
</pre>

### Operation on Hadoop
1. Connect to hadoop
<pre>
cd to_where_yourkey_resides <br>
chmod 400 youkey.pem <br>
ssh –i youkey.pem ubuntu@your_instance_ip<br>
su - hduser<br>
start-all.sh<br>
jps
</pre>
2. Clone the Git project
<pre>git clone https://github.com/luoxialan/BFR.git</pre>
3. Copy the dataset to HDFS
<pre>
# To copy the text files to HDFS <br>
cd BFR <br>
hadoop dfs -copyFromLocal ./dataset /user/hduser/BRF/dataset <br>
# Now try list the folders <br>
hadoop dfs –ls <br>
</pre>
4. Set up Hadoop Streaming
<pre>
# change directory to HADOOP_HOME <br>
cd /usr/local/hadoop<br>
# create a link to current directory<br>
ln -s contrib/streaming/hadoop-streaming-1.2.1.jar ./hadoop-streaming.jar<br>
</pre>
5. Run Hadoop Streaming
<pre> 
$HADOOP_PREFIX/bin/hadoop jar $HADOOP_PREFIX/hadoop-streaming.jar \ <br>
-input /user/hduser/BRF/dataset/dataset.json \ <br>
-output /user/hduser/BRF/streaming-output \  <br>
-file /BRF/mapper.py \  <br>
-mapper mapper.py \     <br>
-file /BRF/reducer.py \ <br>
-reducer reducer.py     <br>
</pre>