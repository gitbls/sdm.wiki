This is my (lightly edited) personal Custom Phase script. 
```
#!/bin/bash
# My sdm customizations
#
function loadparams() {
    local cf="/usr/local/sdm/sdm-cparse"
    [ "$SDMNSPAWN" == "Phase0" ] && cf="/mnt/sdm/$cf"
    source $cf
    readparams
}
#
# $1 is the phase: "0", "1", or "post-install"
#
phase=$1
pfx="$(basename $0)"
if [ "$phase" == "0" ]
then
    #
    # In Phase 0 all references to directories in the image
    # must be preceded by /mnt/sdm. References not preceded
    # by /mnt/sdm refer to the system on which sdm is running.
    # Hence easy to copy additional files into the image.
    #
    #
    loadparams
    logtoboth "* $pfx Phase 0"
    logfreespace "at start of $pfx Custom Phase 0"
    logtoboth "> $pfx Create NFS mount points"
    for f in h k l rpi ssd
    do
	[ ! -d /mnt/sdm/$f ] && mkdir /mnt/sdm/$f
    done
    
    echo "#/home/${myuser}    192.168.42.0/24(rw,no_root_squash,no_subtree_check,insecure)" >> /mnt/sdm/etc/.my-personal-exports
    
    logtoboth "> $pfx Copy /usr/local/bin config scripts"
    for f in \
	    wlanset \
	    btset \
	    xdmset \
	    tman 
    do
        cp -f /rpi/local/$f /mnt/sdm/usr/local/bin
    done
    
    if [ "$myuser" != "" ]
    then
	# I like to have the same environment on all my systems
	# Copy in the files that I require everywhere
	logtoboth "> $pfx Copy $myuser login files to /mnt/sdm/home/$myuser"
	[ ! -d /mnt/sdm/home/$myuser ] && mkdir /mnt/sdm/home/$myuser
	cp -f /home/$myuser/{.bashrc,.colordiffrc,.dircolors,.emacs,.inputrc,.vimrc,.Xmodmap,.Xdefaults,.tmux.conf} /mnt/sdm/home/$myuser
	echo "source /home/$myuser/.bashrc" > /mnt/sdm/home/$myuser/.bash_profile
	chmod 755 /mnt/sdm/home/$myuser/.bash_profile
	[ ! -d /mnt/sdm/home/$myuser/bin ] && mkdir /mnt/sdm/home/$myuser/bin
	for fd in .icewm \
		      .lftp \
		      .ncftp
	do
	    [ -d /home/$myuser/$fd ] && cp -a -f /home/$myuser/$fd /mnt/sdm/home/$myuser/$fd
	done
	
	logtoboth "> $pfx Copy ssh files"
	cp -a /rpi/my-ssh-files /mnt/sdm/home/$myuser/.ssh
	chmod 700 /mnt/sdm/home/$myuser/.ssh
	mkdir -p /mnt/sdm/home/$myuser/.gnupg
	# This is also set for root (just below). Also see in Phase 1 where /usr/lib/gnupg/scdaemon is hacked
	echo "disable-scdaemon" > /mnt/sdm/home/$myuser/.gnupg/gpg-agent.conf
	chmod 700 /mnt/sdm/home/$myuser/.gnupg
	logtoboth "> $pfx Copy login scripts to /mnt/sdm/root"
	[ ! -d /mnt/sdm/root/orig ] && mkdir /mnt/sdm/root/orig && mv /mnt/sdm/root/.bashrc /mnt/sdm/root/orig
	[ -f /mnt/sdm/root/.bash_profile ] && mv /mnt/sdm/root/.bash_profile /mnt/sdm/root/orig
	cp /home/$myuser/{.bashrc,.colordiffrc,.dircolors,.emacs,.inputrc,.tmux.conf} /mnt/sdm/root
	echo "source /root/.bashrc" > /mnt/sdm/root/.bash_profile
	chmod 755 /mnt/sdm/root/.bash_profile
	cp -a /mnt/sdm/home/$myuser/.ssh /mnt/sdm/root/.ssh
	chown -R root.root /mnt/sdm/root/.ssh
	mkdir -p /mnt/sdm/root/.gnupg
	echo "disable-scdaemon" > /mnt/sdm/root/.gnupg/gpg-agent.conf
	chmod 700 /mnt/sdm/root/.gnupg
    fi
    
    logtoboth "> $pfx Copy systemd services"
    cp $csrc/systemd/*.service         /mnt/sdm/etc/systemd/system

    logtoboth "> $pfx Disable /mnt/sdm/etc/profile.d/wifi-check.sh and sshpwd.sh"
    [ -f /mnt/sdm/etc/profile.d/wifi-check.sh ] && mv /mnt/sdm/etc/profile.d/wifi-check.sh /mnt/sdm/etc/profile.d/sdm.wifi-check.sh
    [ -f /mnt/sdm/etc/profile.d/sshpwd.sh ] &&     mv /mnt/sdm/etc/profile.d/sshpwd.sh /mnt/sdm/etc/profile.d/sdm.sshpwd.sh
    
    logfreespace "at end of $pfx Custom Phase 0"
    logtoboth "* $pfx Phase 0 Completed" 

elif [ "$phase" == "1" ]
then
    #
    # Phase 1 (in nspawn)
    #
    # In Phase 1 all references to directories in the image can be direct
    #
    loadparams
    logtoboth "* $pfx Phase 1"
    logfreespace "at start of $pfx Custom Phase 1"
    
    if [[ ! "$custom1" =~ "nohaveged" ]]
    then
	logtoboth "> $pfx Disable rng-tools and install haveged"
	doapt "install --yes --no-install-recommends haveged" $showapt
	systemctl disable rng-tools > /dev/null 2>&1
	systemctl disable rng-tools-debian > /dev/null 2>&1   # On some systems it is named this
	systemctl enable haveged > /dev/null 2>&1
    else
	logtoboth "> $pfx Skip replace rng-tools with haveged"
    fi

    logtoboth "> $pfx Add group 'mygroup'"
    groupadd -g 3700 mygroup
    usermod -a -G 4300 bls

    logfreespace "at end of $pfx Custom Phase 1"
    logtoboth "* $pfx Custom Phase 1 completed"
else
    #
    # Post-install edits
    #
    loadparams
    logtoboth "* $pfx Custom Phase post-install"
    logfreespace "at start of $pfx Custom Phase post-install"

    #
    # Disable gnugp scdaemon error completely
    #
    logtoboth "> $pfx Eliminate gnupg scdaemon error messages"
    if [ ! -f /usr/lib/gnupg/scadaemon ]
    then
	cat > /usr/lib/gnupg/scdaemon <<EOF
#!/bin/bash
exit 0
EOF
	chmod 755 /usr/lib/gnupg/scdaemon
    fi

    if [ -f /etc/default/nfs-kernel-server ]
    then
	logtoboth "> Change nfsd process count from 8 to 4 in /etc/default/nfs-kernel-server"
	sed -i "s/RPCNFSDCOUNT=8/RPCNFSDCOUNT=4/" /etc/default/nfs-kernel-server
	logtoboth "> $pfx Eliminate NFS /run/rpc_pipefs/nfs/blocklayout boot message"
	mkdir /etc/systemd/system/nfs-blkmap.service.d
	cat > /etc/systemd/system/nfs-blkmap.service.d/fixpipe.conf <<EOF
[Service]
ExecStartPre=/usr/sbin/modprobe blocklayoutdriver
EOF
    fi

    if [[ ! "$custom1" =~ "nopostfix" ]]
    then
	#
	# Installs postfix as a satellite system.
	# Need to do final fixups in First Boot so that environment is correct
	#
	logtoboth "> $pfx Install postfix"
	debconf-set-selections <<< "postfix postfix/main_mailer_type select Satellite system"
	debconf-set-selections <<< "postfix postfix/mailname string $domain"
	debconf-set-selections <<< "postfix postfix/relayhost string $custom2"
	doapt "install --yes --no-install-recommends bsd-mailx postfix libsasl2-modules" $showapt
	cp /etc/postfix/main.cf /etc/postfix/main.cf.orig
	logtoboth "> $pfx Set postfix completion script to run after first boot"
	pf01="/etc/sdm/0piboot/080-complete-postfix.sh"
	[ -f $pf01 ] && rm -f $pf01
	cat > $pf01 <<EOF
#!/bin/bash
source /usr/local/sdm/sdm-cparse ; readparams
sed -i "s/raspberrypi.\$domain/\$hostname.\$domain/" /etc/postfix/main.cf
sed -i "s/\$domain,//" /etc/postfix/main.cf               # Remove domain name from mydestinations (was first in list. If it moves, this breaks)
#Rerun make-ssl-cert now that host name is known
make-ssl-cert generate-default-snakeoil --force-overwrite
newaliases
systemctl enable postfix
EOF
	chmod 755 $pf01
	systemctl disable postfix
	echo "root: myemail@somewhere.com" >> /etc/aliases
	echo "bls:  myemail@somewhere.com" >> /etc/aliases
    fi
    logfreespace "at end of $pfx Custom Phase post-install"
    logtoboth "* $pfx Custom Phase post-install Completed"
fi
exit 0

```