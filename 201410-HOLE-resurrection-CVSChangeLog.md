# CVSChangeLog
Created Saturday 04 October 2014

osmart@fuji01vm:~/backup/hole/fromcvs/hole2$ **cat ChangeLog** 
2005-01-12 14:20  osmart


* src/machine_dep.g77: pick up any errors in reading out of date


2005-01-12 14:11  osmart


* src/: Makefile, hole.f, machine_dep.g77, makver.f: bug fix to

  sort out problem with non-english date output

2005-01-12 13:43  osmart


* src/vertim.f: shouldn't have been put into cvs


2005-01-12 13:42  osmart


* src/: Makefile, vertim.f: -static added to make - vertim

  shouldn't have been put into CVS

2005-01-12 13:34  osmart


* examples/000_README.txt,

  examples/01_gramicidin_1grm/01_1grm_single.pdb,
  examples/01_gramicidin_1grm/01_example.inp,
  examples/01_gramicidin_1grm/01_example_2dmaps.inp,
  examples/02_choleratoxin_1chb/02_1chb.pdb,
  examples/02_choleratoxin_1chb/02_hole.inp,
  examples/03_maltoporin_1af6/03_1af6.pdb,
  examples/03_maltoporin_1af6/03_example.inp,
  examples/03_maltoporin_1af6/03_example_connolly.inp, exe/sphqpt,
  exe/surface, rad/amberuni.rad, rad/bondi.rad, rad/hardcore.rad,
  rad/simple.rad, rad/xplor.rad, src/FREDAINC, src/Makefile,
  src/VTCONTROLINC, src/addend.f, src/calper.f, src/cguess.f,
  src/cirova.f, src/coarea.f, src/coarea.f.cse, src/coarea.f.lreg,
  src/concal.f, src/freda.f, src/fredainc, src/get_rec_commands.f,
  src/h2dmap.f, src/hcapen.f, src/hcapgr.f, src/helefi.f,
  src/hocapd.f, src/hocapr.f, src/hodotb.f, src/hodotc.f,
  src/hodotu.f, src/hograp.f, src/holcal.f, src/hole.f,
  src/holeen.f, src/hollin.f, src/holset.f, src/homulf.f,
  src/honewp.f, src/honewv.f, src/hopegg.f, src/horadr.f,
  src/horchr.f, src/hosetg.f, src/hp_flush.c, src/hsbxen.f,
  src/hsbxmi.f, src/hsurfp.f, src/hydasc.f, src/labqpt.f,
  src/lastf.f, src/linter.f, src/lpause.f, src/machine_dep.c2a,
  src/machine_dep.g77, src/machine_dep.g77_dos, src/machine_dep.hp,
  src/machine_dep.rs6000, src/machine_dep.sg, src/make_pmap.f,
  src/makver.f, src/newop.f, src/peg_writeall_header.f,
  src/ptgen.f, src/qgetbi.f, src/qhsp.f, src/qplot.f, src/qpspic.f,
  src/qpswr.f, src/qpt_conv.f, src/qptdot.f, src/qptins.f,
  src/qptkin.f, src/qpto.f, src/qptras.f, src/qptspl.f,
  src/qptsyb.f, src/qptvmd.f, src/qptvrm.f, src/qreadi.f,
  src/qusemx.f, src/ratcal.f, src/raten.f, src/ratesc.f,
  src/rcontr.f, src/readse.f, src/sbdclo.f, src/sbgen.f,
  src/sbgrow.f, src/sos_triangle.c, src/sph_process.f,
  src/sph_process_read.f, src/sphpeg.f, src/sphqpc.f, src/sphqpu.f,
  src/sphtri.f, src/ssafn2.f, src/textat.f, src/trisphere.f,
  src/tsatr.f, src/tsradr.f, src/ut_strings.f, src/ut_vector.f,
  src/vdrcon.f, src/vdset.f, src/vdwdot.f, src/vertim.f,
  src/vmd_triangles_to_lines.f, src/whatu.f, src/wmolqp.f,
  src/wpdbsp.f, src/2dmap_with_gnuplot/bln2gnu.f,
  src/2dmap_with_gnuplot/capost2gnu.f,
  src/2dmap_with_gnuplot/compile_and_link_script,
  src/2dmap_with_gnuplot/f77, src/2dmap_with_gnuplot/grd2gnu.f,
  src/2dmap_with_gnuplot/make_post2gnu.f,
  src/retired_routines/check_number_of_atoms_in_pdb_file.f,
  src/retired_routines/check_number_of_atoms_in_pdb_file_link.com,
  src/retired_routines/comp_link.com,
  src/retired_routines/f77_alpha_linux_script,
  src/retired_routines/hole_help,
  src/retired_routines/hole_link.com,
  src/retired_routines/labqpt_link.com,
  src/retired_routines/make_pmap_link.com,
  src/retired_routines/msms2vmd.f,
  src/retired_routines/msms2vmd_link.com,
  src/retired_routines/qplot_link.com,
  src/retired_routines/qpt_conv_link.com,
  src/retired_routines/sos_triangle_link.com,
  src/retired_routines/sph2surf_input.f,
  src/retired_routines/sph2surf_input_link.com,
  src/retired_routines/sph2vrml.c,
  src/retired_routines/sph2vrml_link.com,
  src/retired_routines/sph_process_link.com,
  src/retired_routines/sphqpc.f, src/retired_routines/sphqpt.f,
  src/retired_routines/sphqpt_link.com,
  src/retired_routines/sphqpu.f, src/retired_routines/surf2vmd.f,
  src/retired_routines/surf2vmd_link.com,
  src/retired_routines/surface.c,
  src/retired_routines/surface_link.com,
  src/retired_routines/vdwdot_link.com,
  src/retired_routines/vmd_triangles_to_lines_link.com: Initial
  revision

2005-01-12 13:34  osmart


* examples/000_README.txt,

  examples/01_gramicidin_1grm/01_1grm_single.pdb,
  examples/01_gramicidin_1grm/01_example.inp,
  examples/01_gramicidin_1grm/01_example_2dmaps.inp,
  examples/02_choleratoxin_1chb/02_1chb.pdb,
  examples/02_choleratoxin_1chb/02_hole.inp,
  examples/03_maltoporin_1af6/03_1af6.pdb,
  examples/03_maltoporin_1af6/03_example.inp,
  examples/03_maltoporin_1af6/03_example_connolly.inp, exe/sphqpt,
  exe/surface, rad/amberuni.rad, rad/bondi.rad, rad/hardcore.rad,
  rad/simple.rad, rad/xplor.rad, src/FREDAINC, src/Makefile,
  src/VTCONTROLINC, src/addend.f, src/calper.f, src/cguess.f,
  src/cirova.f, src/coarea.f, src/coarea.f.cse, src/coarea.f.lreg,
  src/concal.f, src/freda.f, src/fredainc, src/get_rec_commands.f,
  src/h2dmap.f, src/hcapen.f, src/hcapgr.f, src/helefi.f,
  src/hocapd.f, src/hocapr.f, src/hodotb.f, src/hodotc.f,
  src/hodotu.f, src/hograp.f, src/holcal.f, src/hole.f,
  src/holeen.f, src/hollin.f, src/holset.f, src/homulf.f,
  src/honewp.f, src/honewv.f, src/hopegg.f, src/horadr.f,
  src/horchr.f, src/hosetg.f, src/hp_flush.c, src/hsbxen.f,
  src/hsbxmi.f, src/hsurfp.f, src/hydasc.f, src/labqpt.f,
  src/lastf.f, src/linter.f, src/lpause.f, src/machine_dep.c2a,
  src/machine_dep.g77, src/machine_dep.g77_dos, src/machine_dep.hp,
  src/machine_dep.rs6000, src/machine_dep.sg, src/make_pmap.f,
  src/makver.f, src/newop.f, src/peg_writeall_header.f,
  src/ptgen.f, src/qgetbi.f, src/qhsp.f, src/qplot.f, src/qpspic.f,
  src/qpswr.f, src/qpt_conv.f, src/qptdot.f, src/qptins.f,
  src/qptkin.f, src/qpto.f, src/qptras.f, src/qptspl.f,
  src/qptsyb.f, src/qptvmd.f, src/qptvrm.f, src/qreadi.f,
  src/qusemx.f, src/ratcal.f, src/raten.f, src/ratesc.f,
  src/rcontr.f, src/readse.f, src/sbdclo.f, src/sbgen.f,
  src/sbgrow.f, src/sos_triangle.c, src/sph_process.f,
  src/sph_process_read.f, src/sphpeg.f, src/sphqpc.f, src/sphqpu.f,
  src/sphtri.f, src/ssafn2.f, src/textat.f, src/trisphere.f,
  src/tsatr.f, src/tsradr.f, src/ut_strings.f, src/ut_vector.f,
  src/vdrcon.f, src/vdset.f, src/vdwdot.f, src/vertim.f,
  src/vmd_triangles_to_lines.f, src/whatu.f, src/wmolqp.f,
  src/wpdbsp.f, src/2dmap_with_gnuplot/bln2gnu.f,
  src/2dmap_with_gnuplot/capost2gnu.f,
  src/2dmap_with_gnuplot/compile_and_link_script,
  src/2dmap_with_gnuplot/f77, src/2dmap_with_gnuplot/grd2gnu.f,
  src/2dmap_with_gnuplot/make_post2gnu.f,
  src/retired_routines/check_number_of_atoms_in_pdb_file.f,
  src/retired_routines/check_number_of_atoms_in_pdb_file_link.com,
  src/retired_routines/comp_link.com,
  src/retired_routines/f77_alpha_linux_script,
  src/retired_routines/hole_help,
  src/retired_routines/hole_link.com,
  src/retired_routines/labqpt_link.com,
  src/retired_routines/make_pmap_link.com,
  src/retired_routines/msms2vmd.f,
  src/retired_routines/msms2vmd_link.com,
  src/retired_routines/qplot_link.com,
  src/retired_routines/qpt_conv_link.com,
  src/retired_routines/sos_triangle_link.com,
  src/retired_routines/sph2surf_input.f,
  src/retired_routines/sph2surf_input_link.com,
  src/retired_routines/sph2vrml.c,
  src/retired_routines/sph2vrml_link.com,
  src/retired_routines/sph_process_link.com,
  src/retired_routines/sphqpc.f, src/retired_routines/sphqpt.f,
  src/retired_routines/sphqpt_link.com,
  src/retired_routines/sphqpu.f, src/retired_routines/surf2vmd.f,
  src/retired_routines/surf2vmd_link.com,
  src/retired_routines/surface.c,
  src/retired_routines/surface_link.com,
  src/retired_routines/vdwdot_link.com,
  src/retired_routines/vmd_triangles_to_lines_link.com: hole2
  initial


