---
title: Herbie's Weekly Update 🗓️
date: 2026 December 14
link-citations: true
---

## 1. Real World Videos

### 1.1. Shrinking the Objects

![ARCtIC pushing the "T" with shrunken object](./IMG_5939_side_by_side.mp4)

### 1.2. Increase EE Mass in LCS

![ARCtIC pushing the "T" with both shrunken objects and a heavier EE in the LCS](./IMG_5940_side_by_side.mp4)

Note that previously (and in C3), the EE had very little mass in the LCS (0.057 kg). This is not accurate to actual robot at all. 

## 2. Tuning

I was able to observe that just changing the mass of the object affected the controller quite a bit:

First, I tried tuning with just increasing the mass of the object, but the tuning didn't really find great hyperparameters, suggesting the task was just significantly harder than the original 0.05 kg version. But then, I remembered that the mass of the EE was also underestimated—it turns out by quite a bit. Thus, I estimated about a 5 kg mass would be more accurate for the EE mass instead of the 0.057 kg it currently uses. 

The next thing I did was to tune with a much heavier EE (about 4 kg) and the 0.2 kg object. The result was better. Here is a video of the new hyperparams pushing a few "T" configurations:

![ARCtIC pushes the "T" in 5 different configs with the new hyperparameters. 4/5 are tight successes](./20261214T_ee4_m0p2_random5_60s.mp4)

Here are those hyperparameters the run found:

```json
{
    "q_obj_pos": 2366495.1021018894,
    "q_obj_ori": 114435.95571771293,
    "q_obj_vel": 0.0,
    "q_ee_pos": 0.0,
    "q_ee_vel": 0.08277742184494899,
    "rho_mult": 0.5531754225608918,
    "rho_lambda": 123766.89858591021,
    "rho_eta": 10981.6950028718,
    "rho_EE_last_iter_mult": 52.971433997322656,
    "rho_x": 20.244916816206775,
    "rho_u": 0.13326280778959546,
    "R_val": 3.559754645073643,
    "kp_ee": 11.4,
    "kd_ee": 1.14,
    "schur_ridge": 1e-07,
    "alpha": 0.000363043323648534,
    "alpha_velocity_mult": 13.333333333333334
}
```

