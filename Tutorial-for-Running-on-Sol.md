author: Tianyu Zhang
1. ## Get an Account on the ASU Supercomputers
[How to request an account for using Sol Supercomputer](https://cores.research.asu.edu/research-computing/get-started/create-an-account?check_logged_in=1)

Once the form is submitted, your request will be reviewed and your account will be created within two business days. An email with onboarding instructions will be sent to you once your account is ready. 

[More Account request and setup related information](https://asurc.atlassian.net/wiki/spaces/RC/pages/45121555/Getting+an+Account+on+the+ASU+Supercomputers)

2. ## Preparation before login

Before you connect to login to Sol server, make sure you have already connected to the ASU vpn with Cisco Secure Client. Following the instructions from the link to setup Cisco Secure Client.

[Detailed Start Guide](https://getprotected.asu.edu/services/identity-and-access-management/secure-network-access)

**NOTE**: Only need this when you are not connected to ASU Internet (off-campus). 

Once you launch the Cisco AnyConnect Secure Mobility Client, you will be prompted with the following window:
![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/5501b235-5c2f-45a7-83b8-faea9b3ff788)

**NOTE**: Access to the ASU VPN (virtual private network) for faculty and staff  is now two-factor enabled for both the Cisco AnyConnect VPN client and the VPN website. [See this KB Article for more information.](https://asu.service-now.com/kb_view.do?sysparm_article=KB0015179)

To use SSLVPN to have a dedicated tunnel for all traffic from your laptop back through the ASU SSLVPN, for example, in the special case you are traveling in China, use: “**sslvpn.asu.edu/tunnel**.” 

To see more information on the types of VPN ASU provides, see the definitions and more information at the bottom of this KB in the section labeled VPN Definitions and Information

Students and student resources such as the Library can continue to use the current site address:**sslvpn.asu.edu**

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/22c60b74-b47b-4f58-9f1f-b116ecbb73e7)

**You will be prompted for your login credentials**

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/713e8cad-b1b0-499b-8a49-08b8e2c6353c)
* **Username** - Enter your ASURITE 
* **Password** - Enter your ASURITE PASSWORD
* Enter the name of an **Authentication Factor** - Enter name of desired (DUO 2FA code) authentication method, see below for details.

**Authentication Factor Options**:

**The third box is used to enter a second authentication factor.**

* Type **push**into the box to receive a Duo push notification from the Duo app on your smartphone, then click "OK". After you confirm the Duo push notification on your smartphone, you will be logged into the ASU 2FA VPN.

* Type **phone** into the box to receive a Duo phone call notification, then click “OK”. When you receive the phone call, just follow the automated instructions and you will be logged into the ASU 2FA VPN.

* Type **sms** into the box to receive a code via text message, then click "OK". If you enter sms, a code will be sent to you and the Cisco AnyConnect authentication box will appear again.  Re-enter your ASURITE ID, password, and in the third box enter the passcode you received from the Duo sms message to log into the ASU 2FA VPN.

* Enter a **Duo Passcode**. You can obtain a Duo passcode by starting the Duo app on your smartphone, clicking on the "key" button associated with your Arizona State University Duo account and then typing in the displayed code into the authentication factor field. This option does not require a cell or internet connection. The Duo app generates the code when you push the "key" button in the Duo app (red box in the image below). The second image below shows where you type this Duo passcode into the authentication factor dialog box.
Note that for security reasons, you will see dots when typing in both your **ASURITE Password** and **authentication factor** selection (push, phone, sms or Duo passcode) and the actual push, phone, sms or Duo passcode you use to authenticate with.

**Duo Generated Passcode Example:**

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/f96168b4-a519-4301-a2c4-27fd7eb97ca6)

AnyConnect Sign In screen showing where to type in Duo generated passcode:

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/5bd3738f-0819-4798-a1ff-f7a3e633f195)

NOTE: Please be sure your Cisco AnyConnect VPN client is at least version 4.1 so that you have the best possible connectivity available. Two-factor authentication will not work with older client versions.

To disconnect to the VPN, find the icon on the lower right hand corner of your Windows Desktop:

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/bab2dcaa-0167-4f61-acc2-3d38130d1e65)

Right click the icon, and choose either VPN Disconnect or Quit.

![image](https://github.com/pyjiang/pyjiang.github.io/assets/70619095/ba6670f8-b289-470e-ad76-fe811b34fb7a)

3. ## Login to Sol server with the Web Portal or SSH

Web Portal is friendly for new user to virtually see the job processing, file storage and etc.: 

[Web Portal Sol Connection](https://asurc.atlassian.net/wiki/spaces/RC/pages/677478401/Connecting+to+the+Supercomputer+with+the+Web+Portal)

SSH is the most versatile method, we can directly connect to Sol supercomputers by running the command on prompt: 
`ssh ASURITE@login.sol.rc.asu.edu`, where ASURITE means your ASU ID.

[Prompt Sol Connection](https://asurc.atlassian.net/wiki/spaces/RC/pages/1643905025/Connecting+to+the+Supercomputer+with+SSH)

4. ## Environment setup (For Python)

While we normally use conda to set up the environment with a YAML file, here we need to use mamba as the environment manager to set up. 

Here is the detailed link for support:

[Environment Setup Guide](https://asurc.atlassian.net/wiki/spaces/RC/pages/1663827969/Python+on+Sol+-+Using+Environments)

However, if you are using a YAML file to set up your environment, I strongly recommend you not to follow the instructions from the link but directly use the command line:
`conda env create -n <envname> -f <filename>`

While setting up your environment, you can use `-h` frequently to see the guides to remove, update, create, list packages, and etc.
After setup, you can use `resource activate <envname>` and `resource deactivate` to manage the environment you want to use. 

5. ## Running code

**NEVER EVER RUN YOUR COMMAND ON LOGIN SESSION!!!!!!**

It might cause the server portal to be messy and stuck and affect others’ process. 

There are two ways to run your code:

* **Interactive Session**:

  You can request an interactive session with different standards you want including memory space, time, cpu, gpu, node, and etc.

  [Interactive Session](https://asurc.atlassian.net/wiki/spaces/RC/pages/45776897/Starting+Interactive+Sessions)

  [Requesting Resources](https://asurc.atlassian.net/wiki/spaces/RC/pages/1642102826/Requesting+Resources+on+Sol)
 
  After entering your interactive session, you may need to re-activate the environment. And then, feel free to execute your command!

  `CTL+D` to exit the interactive session.

* **Sbatch Job Submission**

  Another way is submitting a job to Sol by a shell script containing the standards and commands you want to run. It might take a longer waiting time as you require more resources for your job. 

  [Job Script Guide](https://asurc.atlassian.net/wiki/spaces/RC/pages/45678605/Creating+SBATCH+scripts)

  I recommend you to modify the error and output file location to a separate directory for collecting and tracking.
  
  Code Example:

  ```
  #!/bin/bash

  #SBATCH -N 1 --mem=4G                    # number of nodes and memeory
  #SBATCH -t 0-03:00:00                    # time in d-hh:mm:ss
  #SBATCH -p general                       # partition
  #SBATCH -q public                        # QOS
  #SBATCH --gres=gpu:2                     # Request one GPUs
  #SBATCH -o <filename to save output>     # file to save job's STDOUT (%j = JobId)
  #SBATCH -e <filename to save error>      # file to save job's STDERR (%j = JobId)

  module load mamba/latest
  source activate <desired environmet>
  <code you want to run>
  ```

Be careful, you can create the job script by creating a notepad file and rename it to sh file format by adding .sh but it might show the error:

```
sbatch: error: Batch script contains DOS line breaks
sbatch: error: instead of expected UNIX line breaks 
```

If so, you can use this command to convert the file to proper format:

`dos2unix myscript.sh`

After you submit your jobs, you can check the status of your jobs by the command: `squeue -u <username>`

If you want to kill a job process, you can use `scancel <jobid>` to do it 

**Time tip: you can type `time` before your desired command to check the process time for completing the command seeing the performance of the code.**

6. ## Recover files
To track the old version of your workspace, you could use `.snapshot` command. 
After logging in your account, you could type `cd .snapshot`, and the directory will be led to the history files containing old versions of your workspace with different date. 

```
[wdizon@login01:~]$ cd ~/.snapshot
[wdizon@login01:~/.snapshot]$ ls
ScheduleName_duration_2023-06-16_12:00/  ScheduleName_duration_2023-06-30_12:00/
ScheduleName_duration_2023-06-17_12:00/  ScheduleName_duration_2023-07-01_12:00/
ScheduleName_duration_2023-06-18_12:00/  ScheduleName_duration_2023-07-02_12:00/
ScheduleName_duration_2023-06-19_12:00/  ScheduleName_duration_2023-07-03_12:00/
ScheduleName_duration_2023-06-20_12:00/  ScheduleName_duration_2023-07-04_12:00/
ScheduleName_duration_2023-06-21_12:00/  ScheduleName_duration_2023-07-05_12:00/
ScheduleName_duration_2023-06-22_12:00/  ScheduleName_duration_2023-07-06_12:00/
ScheduleName_duration_2023-06-23_12:00/  ScheduleName_duration_2023-07-07_12:00/
ScheduleName_duration_2023-06-24_12:00/  ScheduleName_duration_2023-07-08_12:00/
ScheduleName_duration_2023-06-25_12:00/  ScheduleName_duration_2023-07-09_12:00/
ScheduleName_duration_2023-06-26_12:00/  ScheduleName_duration_2023-07-10_12:00/
ScheduleName_duration_2023-06-27_12:00/  ScheduleName_duration_2023-07-11_12:00/
ScheduleName_duration_2023-06-28_12:00/  ScheduleName_duration_2023-07-12_12:00/
ScheduleName_duration_2023-06-29_12:00/  ScheduleName_duration_2023-07-13_12:00/
```
**However**, while it is possible to interact with these files in their current location under .snapshot, it is not recommended to do so. Instead, identify the files you wish to recover (using either command line tools like above, or SFTP/SCP tools like Filezilla or Cyberduck), to copy these files back to your $HOME in a new location.

```
[wdizon@login01:~/.snapshot/ScheduleName_duration_2023-07-07_12:00]$ cp -v usage_compare ~/usage_compare.recovered
'usage_compare' -> '/home/wdizon/usage_compare.recovered'
```
[More information about files recovery](https://asurc.atlassian.net/wiki/spaces/RC/pages/1838907393/Recovering+files+from+HOME)


7. ## Jupiter environment setup(for Python)
https://asurc.atlassian.net/wiki/spaces/RC/pages/1695285256/Jupyter+kernels+on+Sol
