* C16 P3_6 I2C0-SCL
* C17 P3_5 I2C0-SDA

* D17 P0_13 I2C2-SCL
* D18 P0_12 I2C2-SDA

### Essai portant sur i2c{0..2}.
- L'ensemble *i2c0_pins_default* est effacé.
- Les champs *pinctrl-names*, *pinctrl-0* sont effacés.
- Les champs commentés *#size-cells*, *#address-cells* sont effacés.
- Les champs *reg*, *interrupts* et (*status*?) sont obligatoires
```dts
i2c@44e0b000 {
	compatible = "ti,omap4-i2c";
	#address-cells = <0x1>;
	#size-cells = <0x0>;
	ti,hwmods = "i2c1";
	reg = <0x44e0b000 0x1000>;
	interrupts = <0x46>;
	status = "okay";
};

i2c@4802a000 {
	compatible = "ti,omap4-i2c";
	#address-cells = <0x1>;
	#size-cells = <0x0>;
	ti,hwmods = "i2c2";
	reg = <0x4802a000 0x1000>;
	interrupts = <0x47>;
	status = "disabled";
};

i2c@4819c000 {
	compatible = "ti,omap4-i2c";
	#address-cells = <0x1>;
	#size-cells = <0x0>;
	ti,hwmods = "i2c3";
	reg = <0x4819c000 0x1000>;
	interrupts = <0x1e>;
	status = "disabled";
};
```
### Knowledge
* [Device Tree for Dummies](https://events.static.linuxfound.org/sites/events/files/slides/petazzoni-device-tree-dummies.pdf)
* [AM335x § Configure kernel](https://www.olimex.com/wiki/AM335x#Make_new_file_system#Configure_kernel)