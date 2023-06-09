These are (work in progress) build notes for [donkeycar](http://www.donkeycar.com/) platform using [VRX Racing Coyote EBD 1:10](http://www.riverhobby.com/en/detail.php?id=48) as base. See also http://diyrobocars.com/ and http://docs.donkeycar.com/

## TODO
- [x] order components
- [x] make base for components (plywood)
- [x] assemble components
### laptop
- [x] install donkeycar on laptop
### rpi3
- [x] install raspbian on rpi3 (http://docs.donkeycar.com/guide/robot_sbc/setup_raspberry_pi/)
- [x] update raspbian
- [x] configure raspbian
- [x] install donkeycar
- [x] create donkeycar setup 

### Use
- [x] calibration
- [ ] ML model training
- [ ] race!

## BOM (2020)
| component                    | cost  |
| ---------------------------- | ----: |
|[VRX Racing Coyote EBD (RTR)](http://www.riverhobby.com/en/detail.php?id=48)                        | 162 € |
|[Raspberry Pi 3+](https://www.oomipood.ee/product/2842228_raspberry_pi_3_mudel_b_moodul_1_4ghz_1gb) | 42 €  |
|[Raspberry Pi Wide Angle Camera](https://amazon.com/gp/product/B00N1YJKFS)     | 39 €  |
|[SD Card 16GB](https://www.oomipood.ee/kataloog/tme/toode?sku=SDSDUNB-016G-GN3IN)     | 10 €  |
|[Servo Driver PCA9586](https://www.oomipood.ee/product/pca9685_shield_mugandusplaat_mootorite_uhendamiseks_raspberryle?q=pca9685) | 11 €  |
|Step-down USB DC-DC converter with LCD [this](https://www.oomipood.ee/ee/product/ps_step_down_ind_toitemoodul_dc_dc_step_down_1_3_37v_15w_lm2596s_led_n) or [this](https://www.amazon.com/gp/product/B00IWOPS8K) | 12 €  |
|**Total**                        | **276 €** |

### Some EU RC Car shops
* [Photopoint](https://www.photopoint.ee/kaugjuhitavad-autod?&m=5875&fg=3090&os=1&new=0&pp=36&view=grid&s=price_asc)
* [EuroRC](https://www.eurorc.com/)
* [VRX Racing Italy](https://www.vrxracing.it/prodotto/coyote-ebd-suv-110-off-road-elettrico-a-spazzola-2-4-ghz-4wd-rtr-vrx/)
* [Gear7](http://gear7.eu/)

## RPi3+

* [Electronics diagram](../blob/master/Electronics.pdf)

### Wiring
* 3V3 - red
* SDA - yellow
* SDC - green

* GND - black

## PCA9586
* channel 0: ESC/BEC
* channel 1: steering servo

## Software
Default donkeycar image does not work with Raspberry Pi 3+ (only with RPi3). See [here](https://github.com/wroscoe/donkey/issues/230) for a link to RPi3+ compatible image and possible issues and solutions.

RPi3+ image is missing d2 directory with car definition, run this before calibration in rpi:
```
donkey createcar --template donkey2 ~/d2
```

### Calibration
* fwd speed 390 (max 400)
* rwd speed 360 (max 330)

* max right 310 (340?)
* max left  460