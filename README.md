# Cahmd notebook tutorials

Jupyter notebooks that teach [Cahmd](https://cahmd.gitlab.io/cahmdweb/), a code for coupled atomistic
dynamics and Monte Carlo of spins, lattice displacements and electrons, from parametrised models and from
tight binding and first principles.

Each notebook sets up its calculations in Python, runs the Cahmd executables, and checks every result against
an analytic solution or a reference value. The notebooks end with exercises and pointers for further work.
They are stored with their outputs, so the figures can be read here on GitHub without running anything.

## Notebooks

| Notebook | Contents | |
|---|---|---|
| [`spin_dynamics_ase.ipynb`](spin_dynamics_ase.ipynb) | Atomistic spin dynamics of bcc Fe with ASE structures: Larmor precession, a domain wall, magnetisation versus temperature | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/spin_dynamics_ase.ipynb) |
| [`lmto_scf_bcc_Fe.ipynb`](lmto_scf_bcc_Fe.ipynb) | Electronic structure of bcc Fe with the TB-LMTO-ASA code `CahmdLMTO.x`: self-consistency from free atoms, equation of state, spin-split bands and DOS, k-point convergence | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/lmto_scf_bcc_Fe.ipynb) |
| [`omni_surface_Fe001.ipynb`](omni_surface_Fe001.ipynb) | The Fe(001) surface with the layer KKR code `CahmdOMNI.x`: bulk self-consistency, the enhanced surface moment, charges and dipoles behind the work function, layer-resolved DOS with the minority surface state | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/omni_surface_Fe001.ipynb) |
| [`electrons_to_spins.ipynb`](electrons_to_spins.ipynb) | The Curie temperature of bcc Fe from first principles: exchange interactions J_ij from the LMTO Green function (LKAG), their long-range tail, mean field and RPA, Monte Carlo with the Binder cumulant, comparison with experiment | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/electrons_to_spins.ipynb) |
| [`tb_bands_laser.ipynb`](tb_bands_laser.ipynb) | Slater-Koster tight binding of bcc Fe with `CahmdDFT.x`: spin-split bands with and without spin-orbit coupling, an analytic check at Gamma, Fermi level, moments and DOS, then the electrons of all k points under a femtosecond laser pulse and their relaxation in a thermal bath | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/tb_bands_laser.ipynb) |
| [`skyrmions_gneb.ipynb`](skyrmions_gneb.ipynb) | A skyrmion in a film with interface Dzyaloshinskii-Moriya interaction with `CahmdDYN.x`: relaxation, the collapse path and barrier by the geodesic nudged elastic band with a climbing image, the saddle point from the Hessian, the barrier versus field | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/skyrmions_gneb.ipynb) |
| [`magnon_spectra.ipynb`](magnon_spectra.ipynb) | Magnons of bcc Fe with `CahmdDYN.x`: linear spin-wave theory and the spin-wave stiffness, thermal equilibrium against classical spin waves, the dynamic structure factor S(q, ω) of the stochastic LLG at 10 K and at room temperature, softening and broadening of the magnons | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dy8656/cahmd_notebook_tutorials/blob/main/magnon_spectra.ipynb) |

## Getting Cahmd

The notebooks need the Cahmd source code, which is in a private repository on
[GitLab](https://gitlab.com/cahmd/cahmd). Access is granted through a license agreement:

1. Create a free [GitLab account](https://gitlab.com/users/sign_up) if you do not have one yet.
2. Fill out and sign the license agreement from the [download page](https://cahmd.gitlab.io/cahmdweb/download/).
3. Send it together with your GitLab username as described there. You are then added to the repository.

## Requirements

**On your own computer** (Linux or macOS):

- Cahmd, compiled as described in the
  [installation guide](https://cahmd.gitlab.io/cahmdweb/cahmdwiki/installation/quick_installation.html):
  CMake 3.21 or newer, Fortran and C++ compilers, MPI and BLAS/LAPACK. Each notebook names the executables it
  uses, for example `CahmdDYN.x` (`./Cahmd -c DYN`).
- The environment variable `CAHMD_HOME` pointing at the Cahmd directory.
- Python 3.9 or newer with Jupyter, NumPy, SciPy, Matplotlib and [ASE](https://wiki.fysik.dtu.dk/ase/), and the
  Python package `cahmd` from the directory `python/` of Cahmd.

```bash
git clone https://gitlab.com/cahmd/cahmd.git          # needs access, see above
cd cahmd
./Install                                             # configures the build
./Cahmd -c DYN                                        # bin/CahmdDYN.x
export CAHMD_HOME=$(pwd)
pip install -e python/ scipy matplotlib jupyterlab    # also installs numpy and ase

git clone https://github.com/dy8656/cahmd_notebook_tutorials.git
cd cahmd_notebook_tutorials
jupyter lab
```

The runs of a notebook write into the directory `runs/` next to it.

**On Google Colab** nothing needs to be installed. Open a notebook with its "Open in Colab" badge and add a
GitLab [personal access token](https://gitlab.com/-/user_settings/personal_access_tokens) with the scope
`read_repository` as the Colab secret `GITLAB_TOKEN` (key symbol on the left, enable *Notebook access*). The
first code cell then installs the compilers, downloads Cahmd and compiles the executables the notebook needs,
which takes several minutes in every new Colab session. On your own computer that cell does nothing.

## Documentation

- [CahmdWiki](https://cahmd.gitlab.io/cahmdweb/cahmdwiki/): installation, input keywords, tutorials and theory.
  The Python interface is described in
  [Python interface: ASE structures](https://cahmd.gitlab.io/cahmdweb/cahmdwiki/working_with_cahmd/python_ase.html).
- [Examples](https://cahmd.gitlab.io/cahmdweb/examples/): more than a hundred worked examples with inputs,
  reference results and run times.
- [FAQ](https://cahmd.gitlab.io/cahmdweb/faq/) and [bug reports](https://gitlab.com/cahmd/cahmd/-/issues) for
  the code; issues with the notebooks are welcome in this repository.

## License

The notebooks are released under the GNU General Public License v3.0 (see [LICENSE](LICENSE)). Cahmd itself is
distributed under its own license agreement.
