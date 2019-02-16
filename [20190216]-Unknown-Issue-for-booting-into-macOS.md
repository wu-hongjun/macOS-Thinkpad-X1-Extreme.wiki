[20190216]
Many reported that they are having issue booting into macOS. And the issue remains unknown for this issue.
Recently, I did not tweak much with macOS because I needed to use external and eGPU for ML.
So I did not do anything with my macOS for the past month, and I could not boot into macOS as well.
Fortunately, EFI I used for installation still works, although it only gives limited support to macOS.
At least it let me in.
I released a special edition so if you need to just get into macOS while having this issue, check out releases. 

Then I thought, maybe there is something wrong with my EFI.
So I went to my friend zysuper's repo and got his EFI, but the same issue applies.
By comparing output in the -v verbose mode, it looks like I am having same problem in these two EFI.
![](https://github.com/Errrneist/Hackintosh-Thinkpad-X1-Extreme/blob/master/IMG/verbose_compare_20190216.jpg)
More research is in progress.
__________________________________________________________________________________________________________________