# Allegro_Cadence应用与总结日志

## 2025.10.27

- Cadence17.4问题与解决：
- `问题`
- ERROR(SPMHNI-176): Device library error detected.
- ERROR(SPMHNI-189): Problems with the name of device 'MT48LC2M32B2B5-6_SDRAMTSOP86_MT48LC2M32B2B5-6': 'Name is too long.'.
- ERROR(SPMHNI-170): Device 'MT48LC2M32B2B5-6_SDRAMTSOP86_MT' has library errors. Unable to transfer to Allegro.
- 解决
- capture中tools/create netlist设置如下图（默认名字长度由31改为255最大）：
- ![原理图导入到pcb中报错01.png](./imgs/原理图导入到pcb中报错01.png)
- PCB Editor中setup/design parameter editor设置如下图（默认名字长度由31改为255最大）：
- ![原理图导入到pcb中报错02.png](./imgs/原理图导入到pcb中报错02.png)
