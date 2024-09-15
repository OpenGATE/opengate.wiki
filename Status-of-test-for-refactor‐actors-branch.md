**Status**

All done #403 !


- test074 to test059: OK, except the ones below
- test071_test_operator_*_splitting.py: **BUG**⛔️ : SEE LATER 
- test062_apply_g4_cmds.py: OK ⚠️ but not possible to sim.run(False) followed by sim.run(True) while it should be
- test058: **BUG**⛔️ still relevant ??
- test058_iec_six_spheres: *BUG**⛔️ WARNING
- test056, test057: OK
- test054_parallel_geometry.py : **BUG**⛔️
- test053, test052, test051: OK
- test050_let_actor_letd_mt: OK
- test049, test048, test047: OK (even with gan + torch)
- test046: OK
- test045: ⚠️ no more relevant
- test044, test043, test042: OK
- test041: OK ⚠️ except test041_dose_actor_mt_standard_error_of_mean.py, still relevant ? WARNING : need to compute density image on cpp side
- test040: OK (merge #441). ⚠️ ./test040_gan_phsp_pet_gan.py dont work with spawn_proc, while should. 
- test039-31: OK
- **BUG**⛔️ all tests related to motion and dynamic 
- test030: **BUG**⛔️, maybe the first step of the dynamic param is not ok ?
- test029-01: OK 