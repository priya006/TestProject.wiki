# Advanvantage & DisAdvantage of VCS(gitHub)


**Advanvantage:**
Biggest advantage is branching process. Which makes life simple. I can have a branch which only goes for production.
If there is a experiment to be made we can create our own sandbox branch.  I can commit few things and rollback to were I was is greatest advantage too.

**DisAdvantage:**
Certain version of maven release plugin does not work well with git hub. I would call this as disadvantage of
VCS. When doing release:prepare  and other such steps. The maven release plugin would create a commit (Say if the
version was 1.0.1-SNAPSHOT release plugin would make a commit as 1.0.2 in the git hub) . So other developers
can start commiting to the new branch for next release. Git hub looks for atleast one approved message for any pull request/commit made.
The commit made by release plug in is fully automated. There is a work around for this problem. But this issue really made me worry.



# Advanvantage & DisAdvantage of using Docker in dev, testing & deploying


**Pros:**

**Develop:**
A container runs in its own isolated runtime environment with process space and a network stack. This makes it easier to deal with security issues. For example, if there is a malicious script that ends up running on a container, only that container is affected and all other containers are safe

**Test:**

If you need to perform an upgrade during a product’s release cycle, you can easily make the necessary changes to Docker containers, test them, and implement the same changes to your existing containers. This sort of flexibility is another key advantage of using Docker.

**Deploy:**
Rapid deployment is possible with docker. Docker manages to reduce deployment to seconds. This is due to the fact that it creates a container for every process and does not boot an OS. Data can be created and destroyed without worry that the cost to bring it up again would be higher than what is affordable




**Cons:**

Develop:
Less flexibility in operating systems. You need to start a new server to be able to run containers with different operating systems

**Test:**
Docker has some gaps in documentation which is making testing in docker a complex thing sometimes.

**Deploy:**
**Increased** complexity due to an additional layer. This affects not only the deployment but also the development and build


# How do you choose which language to use for a given task? How did you choose the language

1. First of all I will think which language I am comfortable with and in this case I can run a  java program with dockerFile, I need Fileread  and write fucntionality. Which is easy to do in java.


# Testing Methodology (Pls Find all the answers below)

1. QA should be involved from Design process, implementation. If the QA knows the implementation details  it is easy to do the right testing. Code REVIEW plays a vital role in coming up with test cases.

2. If there are wire frames available I will try to break down the wire frames and write test condition first. Gp over those with developers and get there ideas and ask  intelligent questions.

3. If the developer needs a fast  green signal from Qa it is good to do manual testing, If the tests has to go to regression suite or test cases going to  slightly be different for each case not a big difference  those cases automated testing are needed

4. First of all I want to make sure the new feature works ok. If there is a bug it is easy to ask the dev to fix. Since the change will be fresh in there minds. Regression testing is a mandate here. If i have a regression suite I will run them parallel  as i am doing feature testing. I will not concentrate on security & performance testing as a team is doing that.
