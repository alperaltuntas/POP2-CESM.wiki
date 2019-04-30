author: altuntas@ucar.edu
git version: 2.10.2.

Note: The code fragments in this document are bash commands.

### Step 0: Select the tags and branches to move from svn to git:
```
tags_to_migrate=\
"pop2_cesm2_0_rel_n01 pop2_cesm2_0_rel_n02 pop2_cesm2_0_rel_n03 \
pop2_cesm2_0_rel_n04 pop2_cesm2_1_rel_n01 pop2_cesm2_1_rel_n02 \
pop2_cesm2_1_rel_n03 pop2_cesm2_1_rel_n04 \
cesm_pop_2_1_20170107 cesm_pop_2_1_20170119 cesm_pop_2_1_20170120 \
cesm_pop_2_1_20170128 cesm_pop_2_1_20170216 cesm_pop_2_1_20170222 \
cesm_pop_2_1_20170222a cesm_pop_2_1_20170312 cesm_pop_2_1_20170323 \
cesm_pop_2_1_20170404 cesm_pop_2_1_20170425 cesm_pop_2_1_20170505 \
cesm_pop_2_1_20170508 cesm_pop_2_1_20170516 cesm_pop_2_1_20170601 \
cesm_pop_2_1_20170603 cesm_pop_2_1_20170615 cesm_pop_2_1_20170623 \
cesm_pop_2_1_20170702 cesm_pop_2_1_20170703 cesm_pop_2_1_20170710 \
cesm_pop_2_1_20170725 cesm_pop_2_1_20170808 cesm_pop_2_1_20170817 \
cesm_pop_2_1_20170925 cesm_pop_2_1_20170927 cesm_pop_2_1_20171008 \
cesm_pop_2_1_20171017 cesm_pop_2_1_20171115 cesm_pop_2_1_20171116 \
cesm_pop_2_1_20171117 cesm_pop_2_1_20171117b cesm_pop_2_1_20171213 \
cesm_pop_2_1_20171214 cesm_pop_2_1_20171229 cesm_pop_2_1_20180103 \
cesm_pop_2_1_20180205 cesm_pop_2_1_20180216 cesm_pop_2_1_20180322 \
cesm_pop_2_1_20180405 cesm_pop_2_1_20180406 cesm_pop_2_1_20180412 \
cesm_pop_2_1_20180419 cesm_pop_2_1_20180427 cesm_pop_2_1_20180430 \
cesm_pop_2_1_20180501 cesm_pop_2_1_20180512 cesm_pop_2_1_20180514 \
cesm_pop_2_1_20180531 cesm_pop_2_1_20180614 cesm_pop_2_1_20180705 \
cesm_pop_2_1_20180716 cesm_pop_2_1_20180720 cesm_pop_2_1_20180804 \
cesm_pop_2_1_20180829 cesm_pop_2_1_20180830 cesm_pop_2_1_20180912 \
cesm_pop_2_1_20180921 cesm_pop_2_1_20180926 cesm_pop_2_1_20181004 \
cesm_pop_2_1_20181015 cesm_pop_2_1_20181019 cesm_pop_2_1_20181022 \
cesm_pop_2_1_20181219 cesm_pop_2_1_20190115 cesm_pop_2_1_20190118 \
cesm_pop_2_1_20190222 cesm_pop_2_1_20190306 cesm_pop_2_1_20190322 \
cesm_pop_2_1_20190323 cesm_pop_2_1_20190325 cesm_pop_2_1_20190410"

branches_to_migrate=\
"sehires_pop_2_1_20171004 nuopc_cap cesm2_0_x_rel cesm2_1_x_rel"
```

### Step 1: Clone the POP2 SVN repository using "git svn"

```
git svn clone https://svn-ccsm-models.cgd.ucar.edu/pop2 --trunk=trunk --branches=branches --tags=release_tags --tags=trunk_tags --tags=branch_tags --authors-file=svn-pop-authors.txt
cd pop2
```

Note that an authors list file is provided in the command to map from svn authors to git authors.

### Step 2: Migrate the selected tags:

First, temporarily tag the git branches corresponding to old svn tags:
(Note: git-svn clones the svn tags as git branches for some reason.)

```
for tagname in $tags_to_migrate; do
  git tag "temp_$tagname" "refs/remotes/origin/tags/$tagname" 
done
```

Then, remove all the git branches corresponding to old svn tags:
```
git for-each-ref refs/remotes/origin/tags |
cut -d / -f 5- |
grep -v @ |
while read tagname; do
  git branch -r -d "origin/tags/$tagname"
done
```

Now, tag the actual commits where the svn tags (branches, really) were created from, and then remove the temporary tags:
Note: This is necessary because git-svn tags (temp_*) appear as extra commits branched off of master rather than being along the history of master.

```
git for-each-ref --format="%(refname:short)" refs/tags |
cut -c 6- |
while read tagname; do 
 git tag -a $tagname `git rev-list -2 temp_$tagname | tail -1` -m "proper svn tag"
 git tag -d temp_$tagname
done
```
### Step 3: Migrate the selected branches:

First, create the selected git branches from old svn branches:
```
for branchname in $branches_to_migrate; do
  git branch "$branchname" "origin/$branchname"; 
done
```

Then, remove all of the old svn branches:
```
git for-each-ref refs/remotes |
cut -d / -f 4- |
grep -v @ |
while read branchname; do
  git branch -r -d "origin/$branchname"
done
```

### Step 4: Set up and push to the remote repo:
```
git remote add origin https://github.com/ESCOMP/POP2-CESM.git
git push origin --all
git push origin --tags
```

----- 

Reference: https://git-scm.com/book/en/v2/Git-and-Other-Systems-Migrating-to-Git
