Configure crypto domain passthrough
-----------------------------------
As a sys-admin I want to see an overview of crypto domains on my LPAR so that I can decide if to assign them to KVM guests or use them on the host.

 - lszdev -t ap

As a sys-admin I want to see details about crypto domains as necessary step to use crypto features e.g. setup pervasive encryption or confirm that the crypto domain is available for KVM passthrough.

 - lscrypt (-V)

As a KVM host admin I want to configure KVM crypto passthrough

 ... persistently so that I can reboot LPARs without the need to adjust our KVM cluster setup

 - chzdev -t ap -p apmask=... aqmask=...

    ... and to immediately have an effect because I don't want to reboot now

 - chzdev -t ap -a -p apmask=... aqmask=...

 - chzdev -t ap apmask=... aqmask=...

 ... but not persistently because I want to restore a clean system with a reboot

 - chzdev -t ap -a apmask=... aqmask=...

Get support to avoid bad configurations
---------------------------------------
...from chzdev

- configuration conflicts with an existing mediated device (definition, running?)
- configuration conflicts with an existing auto-start mediated device definition

...from mdevctl

- start a device whose CARD.DOMAIN is already in use
- start a device whose CARD.DOMAIN has been moved back to the host
- define a device that's not assigned to vfio_ap
- start a device that's not assigned to vfio_ap anymore
- modify a definition when already in use
- mixed guest assignment (CARD1.DOMAIN1 -> Guest1, CARD2.DOMAIN1 -> Guest2)

Installation
------------
- Have mdevctl; upgrade s390utils
- Don't have mdevctl; install s390utils; install mdevctl (libvirt)

Internal CLI validation
-----------------------
Validate input
- duplicate or invalid cmdline args
- uuid validity
- parent must be matrix
- type must be vfio_ap-passthrough

Questions:
----------
- When are device details (for get command) printed where mdevctl wouldn't already do so?
- Can the lock between pre- and post-callout lead to issues? What if symbol lock file is not defined? - (path /run/lock/s390apconfig.lock)
- Does lock it successfully protect from concurrent actions? / is it enabled?
  Yes, run script in two terminals to infinitely assign/unassign aqmask and another script in another terminal detecting and reporting lock.
```
while true; do
  if [[ -f /run/lock/s390apconfig.lock ]]; then
    echo "FOUND LOCK $(date)"
  fi
done
```

```# cat assign_unassign.sh 
start=$1
stop=$1

while true; do
  for i in $(seq $start $stop); do
    chzdev -t ap -a aqmask=+$i
    chzdev -t ap -a aqmask=-$i
  done
done
```

- Can a second script in the callout folder lead to issues?

Notes:
- Seemingly no unit level tests, risk?
- Seemingly no manpage, debt, could help
- Known issue: mdevctl callout script location - https://github.com/mdevctl/mdevctl/issues/63
- We use three different presentations for the CARD (adapter) and DOMAIN (domain) values:
  - sysfs: number between 0 and 255 in base 2, without prefix (apmask/aqmask)
         - allows for prefixed and signed hexadecimal for value modification
  - lszcrypt: number between 0 and 255 in base 16, without prefix (CARD.DOMAIN)
  - lszdev/chzdev -t ap: number between 0 and 255 in base 10, without prefix (apmask=/aqmask=)
         - allows for signed decimal value and ranges
  - conversion on bash can be done via `echo "obase=10 ibase=16 <number>" | bc` where
    letters must be upper case