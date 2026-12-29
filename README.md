# nukelet's personal ZMK configs

## corne (36 keys)

```sh
$ ZEPHYR_TOOLCHAIN_VARIANT=zephyr west build \
    -s /home/nuke/keebs/zmk/app \
    -d /tmp/zmkbuild --pristine --board nice_nano//zmk -- \
    -DZMK_CONFIG=$HOME/random/zmk-config/config \
    -DZMK_EXTRA_MODULES=$(find $HOME/random/zmk-config/modules -mindepth 1 -maxdepth 1 -type d | tr '\n' ';') \
    -DSHIELD="corne_right nice_view_adapter nice_view"
```

- left: `-DSHIELD=corne_left_peripheral nice_view_adapter nice_view`
- right: `-DSHIELD=corne_right nice_view_adapter nice_view`
- dongle: `-DSHIELD=corne_dongle_pro_micro dongle_screen`

## TODO:

- Document these more thoroughly
- Make the whole setup less of a PITA
  - nix?
- Better documentation for the sofle build
