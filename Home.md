Практическая работа №2

Данная программа предназначена для ведения учёта членов велоклуба.
Есть возможность ввода новых членов, удаления и изменения данных о текущих членах велоклуба.

Примеры функций:

Ввод:

`void GetEntry() {
	printf("Write data...\r\n");
        printf("Name: ");
        scanf("%s", &Entries[count].FIO);
        printf("TypeOfByke: ");
        scanf("%s", &Entries[count].TypeOfBike);
        printf("Stage: ");
        scanf("%s", &Entries[count].Stage);
}`

Добавление:

`void Add() {
	system("clear");
	GetEntry();
	count += 1;
	system("clear");
}`