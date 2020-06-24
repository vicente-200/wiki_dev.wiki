git clone --recurse-submodules  https://gitlab.com/fcj-projects/git-modules/fcj-projects.git


git config --global credential.helper store       (stores the passwords in plain text)


git clone --recurse-submodules --separate-git-dir=/opt/smartgit-repo-git/fcj-projects_repo/.git  https://gitlab.com/fcj-projects/git-modules/fcj-projects.git


using a ssh key

git clone --recurse-submodules --separate-git-dir=/opt/smartgit-repo-git/fcj-projects_repo/.git  git@gitlab.com:fcj-projects/git-modules/fcj-projects.git

Adding an SSH key to your GitLab account

generate the key
ssh-keygen -t ed25519 -C "vazquez200@gmail.com"       (can be any arbritary comment)
Enter file in which to save the key (/home/user/.ssh/id_ed25519): vazquez200@gmail.com   (can be any arbritary name)

or:

ssh-keygen -t rsa -b 2048 -C "vazquez200@gmail.com"    (can be any arbritary comment)
Enter file in which to save the key (/home/user/.ssh/id_ed25519): vazquez200@gmail.com   (can be any arbritary name)
 
    • copy the key: 
xclip -sel clip < ~/.ssh/vazquez200@gmail.com.pub
    • Navigate to http://gitlab.com and sign in.
    • Select your avatar in the upper right corner, and click Settings
    • Click SSH Keys.
    • Paste the public key that you copied into the Key text box.
    • Make sure your key includes a descriptive name in the Title text box, such as Work Laptop or Home Workstation.
    • Include an (optional) expiry date for the key under “Expires at” section. (Introduced in GitLab 12.9.)
    • Click the Add key button.

create/edit the file: 
~/.ssh/config
 
# GitLab.com
	Host gitlab.com
	Preferredauthentications publickey
	IdentityFile ~/.ssh/vazquez200@gmail.com

Multiple accounts on a single GitLab instance
~/.ssh/config

# User1 Account Identity
Host <user_1.gitlab.com>
  Hostname gitlab.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/<example_ssh_key1>

# User2 Account Identity
Host <user_2.gitlab.com>
  Hostname gitlab.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/<example_ssh_key2>








 ssh-agent
SSH_AUTH_SOCK=/tmp/ssh-CGDWTLPMmzkM/agent.25104; export SSH_AUTH_SOCK;
SSH_AGENT_PID=25105; export SSH_AGENT_PID;
echo Agent pid 25105;

ssh-add ~/.ssh/vazquez200@gmail.com
ssh-add -l











Note: The example Host aliases are defined as user_1.gitlab.com and user_2.gitlab.com for efficiency and transparency. Advanced configurations are more difficult to maintain; using this type of alias makes it easier to understand when using other tools such as git remote subcommands. SSH would understand any string as a Host alias thus Tanuki1 and Tanuki2, despite giving very little context as to where they point, would also work.
Cloning the gitlab repository normally looks like this:
git clone git@gitlab.com:gitlab-org/gitlab.git

To clone it for user_1, replace gitlab.com with the SSH alias user_1.gitlab.com:
git clone git@<user_1.gitlab.com>:gitlab-org/gitlab.git

Fix a previously cloned repository using the git remote command.
The example below assumes the remote repository is aliased as origin.
git remote set-url origin git@<user_1.gitlab.com>:gitlab-org/gitlab.git



Set Username and Password in Remote URL
To save credentials you can clone Git repository by setting a username and password on the command line:
$ git clone https://<USERNAME>:<PASSWORD>@github.com/path/to/repo.git

The username and password will be stored in .git/config file as a part of the remote repository URL.



If you have already cloned a repository without setting username and password on the command line, you can always update the remote URL by running the following command:
$ git remote set-url origin https://<USERNAME>:<PASSWORD>@github.com/path/to/repo.git



Save Username and Password in Git Credentials Storage
Run the following command to enable credentials storage in your Git repository:
$ git config credential.helper store
To enable credentials storage globally, run:
$ git config --global credential.helper store
When credentials storage is enabled, the first time you pull or push from the remote Git repository, you will be asked for a username and password, and they will be saved in ~/.git-credentials file.
During the next communications with the remote Git repository you won’t have to provide the username and password.
Each credential in ~/.git-credentials file is stored on its own line as a URL like:
https://<USERNAME>:<PASSWORD>@github.com






Config Username and Password for Different Repositories
Sometimes you may need to use different accounts on the same Git server, for example your company’s corporate account on github.com and your private one.
To be able to configure usernames and passwords for different Git repositories on the same Git server you can enable the useHttpPath option.
By default, Git does not consider the “path” component of an http URL to be worth matching via external helpers. This means that a credential stored for https://example.com/foo.git will also be used for https://example.com/bar.git. If you do want to distinguish these cases, set useHttpPath option to true (source)
Run the following commands to configure Git credentials storage and separate credentials for different repositories on github.com:
$ git config --global credential.helper store
$ git config --global credential.github.com.useHttpPath true
The usernames and passwords for different GitHub repositories will be stored in ~/.git-credentials file separately on their own lines:
https://<USERNAME>:<PASSWORD>@github.com/path/to/repo1.git
https://<USERNAME>:<PASSWORD>@github.com/path/to/repo2.git









sources: 


https://docs.gitlab.com/ee/ssh/
https://www.shellhacks.com/git-config-username-password-store-credentials/







git error: RPC failed; curl 56 GnuTLS


unset all_proxy && unset ALL_PROXY

git config --global http.sslVerify false
git config --global http.postBuffer 1048576000
