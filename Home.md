# Lipid Bicelle Assembly
## Procedure Outline##

1. Change composition of Martini dppc_bilayer.gro to include short-tailed lipids
1. Equilibrate the system
1. Replicate bilayer
1. Increase box size
1. Center the bilayer in the box
1. Remove water
1. Add water ~ 40,000 W
1. Equilibrate using position restraints on every lipid atom
1. Equilibrate with headgroup position restraints
1. 50 ns md run with position restraints on headgroups
1. Run full martini_md.mdp minimization with no position restraints

[RunSim Bash Script](https://github.com/zietzm/gromacs/blob/master/sim/bicelle/Run)

##To-Do##

* Get topology elements for the protein. Make sure to martinize and then check through martini topology file to be sure that we can find the ALA, etc. amino acids inside the topology itp file.

* Update top builder, comp change, etc. to be more generalized. Perhaps use argparse python module to make commands easier. Top builder needs to be updated to include .itp files. Either make them, build them, or automatically include them from previous outputs like insane or martinize. Again, argparse would be helpful.

* Generate bicelle according to own procedure. (Verlet cut-off scheme?)
* Read the VMD manual. Specifically, learn the TK Console language so that we can use it for analysis of outputs. 
* Read literature to determine interesting questions that can be asked about bicelles and the methods that allow us to answer these questions. Eg: analyze trajectory file to determine (what?).

##Done##

* Generate bicelle according to Jiang procedure.

##Timeline##

**25 APR 2016**
Started a new bicelle production run using DXPC and DTPC lipids. Should complete by tomorrow morning at 8:30. I need to start using XSEDE to accelerate these simulations.

**23 APR 2016** 
Reorganized the entire directory structure of this repo and renamed it 'gromacs'. Now that we have a bicelle-generating procedure, it is time to move on and attempt to produce a bicelle with lipids that actually exist, according to Martini's .itp files. I will start by generating a bilayer of DXPC lipids, and will then repeat the same procedure from last time with DTPC and DXPC lipids. These, unlike "DBPC" in the last simulation, will be totally unedited and directly from Martini. This should again make our results more reproducible and credible.

**22 APR 2016**

Success! My last run generated a bicelle. The md output gro file was broken across the pbc but was fixed using trjconv. However, I need to be able to save the coordinates of the last frame in the trajectory so that the three gigabyte file isn't needed every time.

**21 APR 2016**

The last run had to be slowly scaled up because it was blowing up at high thread runs. This was because an already solvated bilayer was solvated further, leading to high concentrations of water at very high densities. To correct the flaws of that run, I have started a new run which first removes all water before it solvates the box. This made the free energy significantly lower, allowing me to run at on all threads. While this is nice for computational reasons, it is indicative of the fact that this simulation should produce more reasonable results.

**20 APR 2016:**

The last production run did not succeed. It produced an endless rectangular bicelle across the z-axis periodic boundary condition. Either I need to increase the box size a lot in the z- direction, or I need to use position restraints much more.

To use position restraints more effectively, I need to make the full, centered bilayer and solvate it. Then, I need to position restrain ALL lipid atoms and run an energy minimization. This should allow water to disperse. Next should be a position restraint run where only the first atom of each lipid headgroup is position-restrained. Hopefully, this should not take too long, and it should result in lipid tails turning inwards. To be safe, this run should have very strong position restraints on the atoms. Now, I could make a production run. But, I think it may be helpful/necessary to put some position restraints in the production run, or at least in a preliminary md run, to be sure that the bicelle does not cross the z- PBC. 

To balance bicelle generation with Periodic boundary conditions, I could position restrain a small radius of lipids in the center of the box. Simply removing PBC after the fact is not effective, because the bicelle will have formed to lack curvature around the edges which are broken. Hence, the endless rectangle.

**19 APR 2016:**

Spent all afternoon revising files and making absolutely sure that RunBicelle.sh is in perfect working order. Came to the conclusion that by running extended position restraint minimizations with the entire bilayer locked into the center of a large box of water, I should be able to keep micelles from budding off. Additionally, noticed that py-change-comp.py was not giving velocities in the output file. Drastically simplified the file to make sure that output .gro files look exactly like I want. Made a new topology builder and new .itp lipid definitions for the position restraint run/topology/molecules. Changed all file names to be consistent and easily readable. Am hoping to send off production run this evening. It should be by far the best run yet, and should (hopefully) be unbroken across boundaries and consistent to experimental results of bicelles. 

Because I centered the bilayer in box and solvated before I ran a minimization, there is huge free energy on the lipids. This means that I am not able to make a production run and am forced to run extended energy minimizations on position restrained lipids.

If I don't receive the result I am looking for, I could run a secondary position restraint run in which a central region of lipids is position restrained. This could be, say, all lipids within half the radius of the entire bilayer. That would keep lipids from breaking across the PBC for a more extended period of time, while allowing the edges curl in and form a bicelle. I am not sure if a separate 'production run' would even be necessary at that point. The extended half position restraint could be adequate. Or, perhaps not. Maybe we need an unrestrained production run to more realistically model the real world. 

**14 APR 2016:**

Spent all morning editing python files and RunSim.sh to include MDAnalysis tools. This DRASTICALLY improved the simplicity of most python files and allows me to totally stop all conversion between pdb, csv, and gro. Everything can now be done in gro files. This afternoon, I need to generate a position restraint file that holds NC3 (and perhaps other atoms) of each lipid at a constant position for a specific minimization, just before the production run. I hope to send this run off tonight so that it can be ready in the morning before the meeting with Bradley, et al. 

**10 APR 2016:**

Simulation with increased box size. Increased Z height to avoid constant crossing of vertical PBC and increased Y length to avoid an endless rectangular "quasi-bicelle". Additionally, with an increased box size, it is necessary to increase the number of water molecules present. For a new box size of 25 25 10, we need 31,000 W to maintain the same water density. I caught an error in ChangeBox.py. It was looking to replace the dppc_bilayer box size instead of the replicated bilayer box size. 

![](https://github.com/zietzm/gromacs-information/blob/master/images/vmBicelle9-2.png)

![](https://github.com/zietzm/gromacs-information/blob/master/images/vmBicelle10.png)

This simulation gave the above lipid bilayer cylinder. Another, identical run gave the second image. A longer minimization with lipid headgroups held in place conducted before the production run should give a better result. Currently, when the system is released for the production run, lipid tails are exposed to water. This leads to very high free energy at the start of the system, and, presumably, to the merging of two bilayer sides to make a cylinder. 

**09 APR 2016:**

Reorganized the directory structure to make things more clear. Results is the directory with files pulled from the workstation. Doc is all forms of documentation like self-made manuals on software usage, etc. Pkg is the current simulation package. This also acts as the working directory. Python bin and StableFiles hold files which have undergone sufficient development for the current project and are now fully functional. In the future, I will use GitHub version control to track changes made. This will allow me to keep my working directory as pkg and track changes without creating a new folder and run package for every major change I make. 


**08 APR 2016:**

Meeting with PI to discuss most recent results. Need to increase box size so that no edge of the bicelle is across a PBC. Additionally, it may be necessary to run a simulation in which bilayer headgroups are fixed so that DBPC do not bud off and form micelles. This simulation would be run, and then the position restraints are be released. Next we could have the production Martini MD run. Such a simulation would allow the bilayer and water to adjust and account for the vacuums created internally before the production run. 


**06-07 APR 2016:**

Generated what appears to be a bicelle. It is difficult to tell because it goes across two periodic boundary conditions (PBC) and is therefore an infinite plane. Additionally, it appears that many short-tailed lipids have budded off and formed micelles.

Created a bash script file to run this simulation in a complete package. Script includes several new python files which to various mundane tasks like generating topology, removing water, converting from PDB to CSV, changing box size, etc.

![](https://github.com/zietzm/gromacs-information/blob/master/images/bicelle1.JPG)
![](https://github.com/zietzm/gromacs-information/blob/master/images/bicelle2.JPG)
![](https://github.com/zietzm/gromacs-information/blob/master/images/bicelle3.JPG)