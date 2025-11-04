# Makefile for Student Management System
object: grade.o main.o menu.o student.o utils.o grade.c main.c menu.c student.c utils.c
	cc -o object grade.o  menu.o student.o utils.o main.o
#grade:$(objects)
	#cc-o grade $(objects)
grade.o:grade.c grade.h 
	cc -c grade.c
main.o:main.c menu.h student.h 
	cc -c main.c
menu.o:menu.c menu.h grade.h utils.h
	cc -c menu.c
student.o:student.c student.h
	cc -c student.c
util.o:utils.c util.h
	cc -c utils.c
clean:
	rm -f  object grade.o  menu.o student.o util.o

