Welcome to the Pr2_3 wiki!
Практическая работа №2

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