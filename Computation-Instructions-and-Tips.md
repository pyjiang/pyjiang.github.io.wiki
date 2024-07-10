## Running code

**NEVER EVER RUN YOUR COMMAND ON LOGIN SESSION!!!!!!**

It might cause the server portal to be messy and stuck and affect others’ process. 

There are two ways to run your code:

* **Interactive Session**:

  You can request an interactive session with different standards you want including memory space, time, cpu, gpu, node, and etc.

  [Interactive Session](https://asurc.atlassian.net/wiki/spaces/RC/pages/1905066208/Initiating+an+Interactive+Session)

  Code Example:

  ```
  interactive -N 2-4 -n 10 -c 5      # this interactive session is requesting 2-4(MIN & MAX) nodes to allow tasks to spread across, with 10 TASKS and 5 CPUs per TASK
  ```
  [Requesting Resources Guide](https://asurc.atlassian.net/wiki/spaces/RC/pages/1908998178/Sol+Hardware+-+How+to+Request)
  
  Requesting Memory:
  ```
  #SBATCH -c 1
  #SBATCH -N 1
  #SBATCH --mem=120G
  or
  interactive -N 1 -c 1 --mem=120G
  ```
  If you do not specify --mem, you will be allocated 2GiB per CPU core OR 24GiB per GPU

  To request more than 512GiB of memory, you will need to use the [highmem partition](https://asurc.atlassian.net/wiki/spaces/RC/pages/1908867081)
  ```
  #SBATCH -p highmem
  #SBATCH --mem=1400G
  ```
  Requesting GPUs:

  To request a GPU, you can specify the -G option within your job request where n stands as the number of GPUs you want to request:
  ```
  #SBATCH -G n
  or 
  interactive -G n
  ```
  To request a specific type of GPU (a100 for example):
  ```
  #SBATCH-G a100:1
  or
  interactive -G a100:1
  ```

  After entering your interactive session, you may need to re-activate the environment. And then, feel free to execute your command!

  `CTL+D` to exit the interactive session.

* **Sbatch Job Submission**

  Another way is submitting a job to Sol by a shell script containing the standards and commands you want to run. It might take a longer waiting time as you require more resources for your job. 

  [Job Script Guide](https://asurc.atlassian.net/wiki/spaces/RC/pages/1905131604/Slurm+-+SBATCH+Job+Scripts)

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

## Recover files
  To track the old version of your workspace, you could use `.snapshot` command. 
  After logging in your account, you could type `cd .snapshot`, and the directory will be led to the history files containing old versions of your 
workspace with different date. 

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
  [More information about files recovery](https://asurc.atlassian.net/wiki/spaces/RC/pages/2054718027/Recovering+files+from+HOME)