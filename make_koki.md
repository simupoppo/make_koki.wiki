# make_koki
## Flexible container loading position set
This programs make you to load container flexibly.
This programs for making pak128.japan addon only! (Not for pak128!).
If you want to use in pak128, please change container figures and some parameters in the program such as freight and top/end length.

## contents

- src  
  - koki_a.png  
  - koki_b.png  
  - koki_c.png   
  - koki_d.png   
  - koki_e.png  
- input.txt (input parameters. If you want to skip writting in terminal, please use it.)  
- make_koki.exe (program file)
- make_koki_ja.exe (program file for japanese)
- make_koki.py (python program)  
- make_koki_ja.py (python program for japanese. UTF-8)  
- make_koki.bat (for windows. SHIFT-JIS.)

## How to use

### Before use
0-1. Put the container track vehicle empty image in the same directory as the programs. Vehicle Empty Image must be drawn in First line (kokiXXX.0.n)! 
0-2. If you put Makeobj in the same directory, you can make not only dat file but also pak file by using "make_koki.bat". 

### Use

1. Input "make_koki.bat" in terminal.
2. After choosing the language, input the car_name, copyright, imagefile-name, length, container-loading number(not available), top speed, cost of the car, running cost of the car,weight of the car, intro_year, retire_year,and container-loading length (top and end).

![wiki_8](https://user-images.githubusercontent.com/118958719/207837195-d8a82d0a-5379-4777-ba0f-2c630b25164e.png)

The red underlined area is what you enter.


Vehicle Empty Image must be drawn in First line (kokiXXX.0.n)!

If you use only make_koki.exe, only the dat file is made. If you want to edit dat files, please do.

You can skip input phase by using "input.txt". Please write input.txt before usinig program and answer the car_name by "isfile" while running program. 


