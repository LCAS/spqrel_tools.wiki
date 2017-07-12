# Deployment to Pepper

Use the [`spqrel_tools/Makefile`](https://github.com/LCAS/spqrel_tools/blob/master/Makefile) to manage this.

It assumes the following:
* Cross-compilation toolchain correctly installed: https://sites.google.com/a/dis.uniroma1.it/peppino/software-setup
* Cross-compialtion toolchain for pepper is called `pepper`
* SDK for C++ locally installed, toolchain names `linux64`
* You need push access to the https://github.com/lcas/spqrel_launch repository
* The following general dir structure (names may vary):
    ```
    <ROOT>
      worktree/
        PetriNetPlans/ (via git clone https://github.com/iocchi/PetriNetPlans.git)
        spqrel_navigation/ (via git clone https://github.com/lcas/spqrel_navigation.git)
        spqrel_tools/ (via git clone https://github.com/lcas/spqrel_tools.git)
      install-<toolchain>/ (will be created as the install location by the Makefile)
    ````

The `Makefile` uses a variable called `TOOLCHAIN` to set the toolchain to be used for everything. Here are the steps to deploy to Pepper, with the default `TOOLCHAIN=pepper`:

1. `cd spqrel_tools` where the `Makefile` is located
1. `make configure` (or `make configure TOOLCHAIN=linux64`): searches for all naoqi packages in the worktree and configures them with the toolchain
1. `make build` (or `make configure TOOLCHAIN=linux64`): searches for all naoqi packages in the worktree and configures them with the toolchain (cross-compiles)
1. `make install` (pulls the latest branch for this toolchain (`pepper`) from https://github.com/lcas/spqrel_launch and then installs everything in the install location (`install-<toolchain>/`) on top of the latest pull.
1. `make push` will push the latest install to the repository 






