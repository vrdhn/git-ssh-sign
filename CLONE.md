# CLONE.md : what to do after you've cloned this repo.

Three things
1. gpg is complcated, use ssh.
2. AUTHORS has public key of trusted commiters
3. Use ssh-agent, and avoid harvesting of private keys.

Author uses keepassxc to manage the ssh keys, YMMV



# pre setup / Assumptions

This command should print the email address you use for this git repository

    git config user.email

This command should print the key you want to use to sign off. It may print others.

    ssh-add -L

# gig config seutp.

If `ssh-add -L` lists exactly one:

	key="$(ssh-add -L)"

And if it lists multiple, choose which one you want

	key="$(ssh-add -L | sed -n 2p)"

Now the config, i prefer not to touch global, and only set for local

    git config gpg.format ssh
    git config commit.gpgsign true
    git config gpg.ssh.allowedSignersFile ./AUTHORS
	git config user.signingKey "$key"

# Add to authors

	echo "$(git config user.email) $key" >> ./AUTHORS

# Signature verification

	 git log --show-signature
