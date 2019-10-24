📅 GitHub Commit History: Python  
----
✏️ LAST UPDATED ON: <i>Oct 23, 2019</i><br><br>
💻 CODE, 📖 DOCUMENTATION/DEMO, and 🔑 LICENSE

Files with:

```diff
+  Additions (A)
!  Modifications (M)
-  Deletions (D)
``` 
         
### 2018:  

<details><summary><a href="" title="Python + BIDS-App"><i>Jan 1, 2018 – Aug 14, 2018</i></a> 💻📖🔑</summary>
<br>

```diff
+  💻 CODE: Python + BIDS-App; 🔑 LICENSE
``` 

<b>Google Summer of Code (GSoC) 2018:</b> 

1. The MATLAB code for voxel-wise resting-state HRF estimation and deconvolution as well as parameter retrieval (RH, TTP, and FWHM) using either <i>canon2dd</i> or <i>(s)FIR</i> is translated to <b><i>Python</i></b>. 
2. A <b><i>BIDS-App</i></b> is built out of it.

<p align="justify">The standalone Python Package<sup><a href="#1">1</a></sup>, along with the BIDS-App through Dockers<sup><a href="#3" title="Dockerfile">3</a></sup> and the MIT License<sup><a href="#5" title="LICENSE">5</a></sup>, can be found on the <a href="https://github.com/BIDS-Apps/rsHRF">BIDS-Apps rsHRF GitHub repository</a> with a first commit on <i>Aug 8, 2018</i>. Before that date, the code was developed on the <a href="https://github.com/compneuro-da/rsHRF">rsHRF GitHub repository</a>. Both applications can be easily accessed/used through the Command Line Interface (CLI; <code>CLI.py</code><sup><a href="#2" title="CLI.py">2</a></sup>). By using <code>CircleCI</code><sup><a href="#4" title="config.yml">4</a></sup>, the passing Docker builds are automatically deployed to PyPi and DockerHub.</p> 	

Files:

1. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/spm_dep/spm.py">📅</a> <a name="1">`spm_dep/spm.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/fourD_rsHRF.py">📅</a> `fourD_rsHRF.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/processing/rest_filter.py">📅</a> `processing/rest_filter.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/processing/knee.py">📅</a> `processing/knee.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/canon/canon_hrf2dd.py">📅</a> `canon/canon_hrf2dd.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/sFIR/smooth_fir.py">📅</a> `sFIR/smooth_fir.py`, <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/parameters.py">📅</a> `parameters.py` (`rsHRF` folder)
2. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/rsHRF/CLI.py">📅</a> <a name="2">`CLI.py` (`rsHRF` folder)
3. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/Dockerfile">📅</a> <a name="3">`Dockerfile`
4. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/.circleci/config.yml">📅</a> <a name="4">`.circleci/config.yml`
5. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/LICENSE">📅</a> <a name="5">`LICENSE`
<br>

```diff
+  📖 DOCUMENTATION/DEMO
``` 

<p align="justify">Detailed instructions on how to use the standalone Python Package and the BIDS-App through Dockers can be found on <a href="http://bids-apps.neuroimaging.io/rsHRF/">http://bids-apps.neuroimaging.io/rsHRF/</a><sup><a href="#6" title="index.md">6</a></sup>. Guidelines for contribution are available in <code>CONTRIBUTORS.md</code><sup><a href="#7" title="CONTRIBUTORS.md">7</a></sup>.</p>

Files:

6. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/index.md">📅</a> <a name="6">`index.md`	
7. <a href="https://github.com/BIDS-Apps/rsHRF/commits/master/CONTRIBUTORS.md">📅</a> <a name="7">`CONTRIBUTORS.md`

</details>

<details><summary><i>Sept 6, 2018 + Nov 6, 2018</i> 💻</summary>
<br>

```diff
!  💻 CODE: 
``` 

* <i>Sept 6, 2018</i>: If `y.size < 3:`, `np.min()` and `np.argmin()` are used instead of the `knee.py`<sup><a href="#1" title="knee.py">1</a></sup> function for the  rsHRF lag estimation; the `knee.py`<sup><a href="#1" title="knee.py">1</a></sup> function is modified accordingly. 
* <i>Nov 6, 2018</i>: Modification of the TR argument in <code>CLI.py</code><sup><a href="#2" title="CLI.py">2</a></sup>. 

</details>

### 2019: 

<details><summary><a href="" title="manipulate the number of processing elements"><i>June 6, 2019</i></a> 💻📖</summary>
<br>

```diff
!  💻 CODE + 📖 DOCUMENTATION/DEMO: number of processing elements 
``` 

<p align="justify">An <code>args.n_jobs/p_jobs</code> parameter is inserted in <code>fourD_rsHRF.py</code><sup><a href="#1" title="fourD_rsHRF.py">1</a></sup>, <code>canon_hrf2dd.py</code><sup><a href="#1" title="canon_hrf2dd.py">1</a></sup>, and <code>smooth_fir.py</code><sup><a href="#1" title="smooth_fir.py">1</a></sup> to manipulate the <b><i>number of processing elements</i></b> while conducting parallel computations.</p>

</details>