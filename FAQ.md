Issue: TSplicedFont failed creating descriptor

When attempting El Capitan update, it hangs only on the last 1 second of install.  The log states this;
 
Chooser[438:7016] TSplicedFont failed creating descriptor for:
Oct  3 05:56:45 MacBook-Pro Unknown[439]: (
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         {
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         UnicodeRange = "<__NSCFCharacterSet: 0x7fe26c5d3940>";
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         name = NotoSansBuhid;
Oct  3 05:56:45 MacBook-Pro Unknown[439]:     },
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         {
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         UnicodeRange = "<__NSCFCharacterSet: 0x7fe26c5d39f0>";
Oct  3 05:56:45 MacBook-Pro Unknown[439]:         name = NotoSansHanunoo;
Fix: Wait until it finishes

Issue: 
Fix: