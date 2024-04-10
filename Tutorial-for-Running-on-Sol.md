# Tutorial for Running on Sol
1. ## Get an Account on the ASU Supercomputers
[How to request an account for using Sol Supercomputer](https://cores.research.asu.edu/research-computing/get-started/create-an-account?check_logged_in=1)

Once the form is submitted, your request will be reviewed and your account will be created within two business days. An email with onboarding instructions will be sent to you once your account is ready. 

[More Account request and setup related information](https://asurc.atlassian.net/wiki/spaces/RC/pages/45121555/Getting+an+Account+on+the+ASU+Supercomputers)

2. ## Preparation before login

Before you connect to login to Sol server, make sure you have already connected to the ASU vpn with Cisco Secure Client. Following the instructions from the link to setup Cisco Secure Client.

[Detailed Start Guide](https://getprotected.asu.edu/services/identity-and-access-management/secure-network-access)

3. ## Login to Sol server with the Web Portal or SSH

### Web Portal is friendly for new user to virtually see the job processing, file storage and etc.: 

[Web Portal Sol Connection](https://asurc.atlassian.net/wiki/spaces/RC/pages/677478401/Connecting+to+the+Supercomputer+with+the+Web+Portal)

### SSH is the most versatile method, we can directly connect to Sol supercomputers by running the command on prompt: 
`ssh ASURITE@login.sol.rc.asu.edu`, where ASURITE means your ASU ID.

[Prompt Sol Connection](https://asurc.atlassian.net/wiki/spaces/RC/pages/1643905025/Connecting+to+the+Supercomputer+with+SSH)

4. ## Environment setup

While we normally use conda to set up the environment with a YAML file, here we need to use mamba as the environment manager to set up. 

Here is the detailed link for support:

[Environment Setup Guide](https://asurc.atlassian.net/wiki/spaces/RC/pages/1663827969/Python+on+Sol+-+Using+Environments)

However, if you are using a YAML file to set up your environment, I strongly recommend you not to follow the instructions from the link but directly use the command line:
`conda env create -n <envname> -f <filename>`

While setting up your environment, you can use `-h` frequently to see the guides to remove, update, create, list packages, and etc.
After setup, you can use `resource activate <envname>` and `resource deactivate` to manage the environment you want to use. 

5. ## Running code

### NEVER EVER RUN YOUR COMMAND ON LOGIN SESSION!!!!!!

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
https://asurc.atlassian.net/wiki/spaces/RC/pages/1838907393/Recovering+files+from+HOME

7. ## Jupyter environment setup
https://asurc.atlassian.net/wiki/spaces/RC/pages/1695285256/Jupyter+kernels+on+Sol
