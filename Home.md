# Deployment to Pepper

## On compile machine (NOT Pepper)
Use the [`spqrel_tools/Makefile`](https://github.com/LCAS/spqrel_tools/blob/master/Makefile) to manage this.

It assumes the following:
* Cross-compilation toolchain correctly installed: https://sites.google.com/a/dis.uniroma1.it/peppino/software-setup
* Cross-compialtion toolchain for pepper is called `pepper`
* SDK for C++ locally installed, toolchain names `linux64`
* You need push access to the SPQReL deployment repository https://github.com/lcas/spqrel_launch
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
1. `make build` (or `make build TOOLCHAIN=linux64`): searches for all naoqi packages in the worktree and configures them with the toolchain (cross-compiles)
1. `make install` (or `make install TOOLCHAIN=linux64`): pulls the latest branch for this toolchain (`pepper`) from https://github.com/lcas/spqrel_launch and then installs everything in the install location (`install-<toolchain>/`) on top of the latest pull.
1. `make push` (or `make push TOOLCHAIN=linux64`) will push the latest install to the [deployment repository](https://github.com/lcas/spqrel_launch)

## On Pepper

At the first time, the [deployment repository](https://github.com/lcas/spqrel_launch) needs to be cloned. A version of `git` should be installed in `~/.local/bin` which is in the `$PATH` by default (download from https://github.com/LCAS/spqrel_launch/raw/pepper/bin/git, via `wget https://github.com/LCAS/spqrel_launch/raw/pepper/bin/git` and put it into `~/.local/bin`)

```
git clone --depth 1 --recursive -b pepper git://github.com/lcas/spqrel_launch.git
```

This creates a shallow clone (`--depth 1`) and only for the `pepper` branch, to save disk space

This contains a `setup.bash`, which should be sourced (`source ~/spqrel_launch/setup.bash`)

In later updates, just run `git pull` in the cloned repository. 

*Note: The `git` version on Pepper does not support `https` due to missing libraries on pepper. Only `git+ssh` is working.

# Working in the SPQReL git tree

The `spqrel_launch` tree contains the cross-compiled binaries in `lib/` and `bin/`, and under worktree it has all the other repositories checked out as submodules. Now, submodules are a bit of pain sometimes. Here's how we should use it.

1. go to a submodule to work in it: `cd worktree/spqrel_tools`
1. make sure it tracks `master` (or whatever branch you want): `git checkout master`
1. work in this and commit changes whenever necessary







