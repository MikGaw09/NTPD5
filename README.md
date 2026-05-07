# NTPD5
# Zadanie 1
Zadanie polegało na stworzeniu pliku .dockerignore. Plik ten służy do oddzielenia środowiska pracy od gotowego kontenera, tak aby nie zaśmiecać jego pamięci. Ponadto należało stworzyć konto na Google Run Cloud oraz Renderze 
### plik dockerignore
<img width="295" height="308" alt="image" src="https://github.com/user-attachments/assets/d424f6a2-7ca9-4ff8-b347-d2b851cacee7" />

# Zadanie 2
Po przejściu kroków opisanych w zadaniu należało zbudować oraz wypchnąć obraz kontenera. Po włączeniu Container Registry, kontener nadal nie chciał przechodzić dlatego należało również uruchomić Artifactor Registry 
## uruchamianie
<img width="950" height="44" alt="image" src="https://github.com/user-attachments/assets/172145b8-76e0-43fb-a72f-ee361d6d6a90" />

budowanie obrazu na serwerach google
<img width="1079" height="493" alt="image" src="https://github.com/user-attachments/assets/b62f1a98-f6ec-4d30-9811-33e4f736bcc6" />
# Zadanie 3A
Kontynuacją poprzedniego zadania jest uruchomiene aplikacji na Gcloud. Zmiennyti środowiskowymi jakie wykorzystałem była zmiana wartości portu w pliku dockerfile ze sztywnej wartości na wartość $PORT. Ta zmienna środowiskowa jest automatycznie ustawiana przez Gcloud. Ponadto zedytowałem skalowanie na przedział od 1 do 5
## deploy aplikacji
<img width="1040" height="63" alt="image" src="https://github.com/user-attachments/assets/3ae4ac1b-4967-4687-bf5c-75aa756448bf" />
## Skalowanie instancji
<img width="562" height="141" alt="image" src="https://github.com/user-attachments/assets/da45fbd4-dbcb-44bd-a8ab-fc1044e0cb75" />
## test endpointu predict na gcloud 
<img width="621" height="466" alt="image" src="https://github.com/user-attachments/assets/b7b0392b-82c3-49a9-950f-b269fbabfe42" />

# Zadanie 3B
W tym zadaniu należało wdrożyć tą samą aplikację lecz za pomocą Rendera. Serwis ten umożliwia hostowanie aplikacji z wykorzystaniem repozytorium na GitHubie. Jest to o wiele wygodniejsze rozwiązanie względem Gcloud, ponieważ deployowanie aplikacji jest o wiele bardziej zautomatyzowane. W ustawieniach również dodałem zmienną środowiskową $PORT tak aby konfiguracja poprzez dockera przebiegła pomyślnie
### Ustawienia rendera 
<img width="1866" height="624" alt="image" src="https://github.com/user-attachments/assets/9311a108-f5c4-4d2b-b240-ac8346fc686b" />

## test endpointu predict na render
<img width="515" height="486" alt="image" src="https://github.com/user-attachments/assets/e9e15bb0-a950-4c69-a087-302ff9a2aed9" />

# Zadanie 4

## Podejście serverless 
### Zalety:
1. Automatyzacja skalowania
2. Brak problemów z zarządzaniem maszynami
3. Opłaty obowiązują jedynie w momencie wywołania aplikacji
### Wady: 
1. Wybudzanie aplikacji po przerwie
2. Przy aplikacjach z dużym ruchem może być mniej opłacalna
3. Większa zależność od dostawcy usługi

## Podejście server
### Zalety
1. Dowolna konfiguracja systemu
2. Serwer jest cały czas w ruchu, nie trzeba go wybudzać
3. Prywatność
### Wady
1. Utrudnione skalowanie względem serverless
2. Utrzymanie prawidłowego stanu serwera
3. Niezależne od ruchu w aplikacji koszty

# Zadanie 5
Korzystając z Gcloud run jesteśmy w stanie ustawiać zmienne środowiskowe. Po wprowadzeniu takich zmian należy przeładować kontener i na nowo zpushować na chmurę
## dodanie zmiennej srodowiskowej do endpointu
<img width="325" height="32" alt="image" src="https://github.com/user-attachments/assets/42d9ab90-e451-4a03-bec4-8776ef0d7d2f" />
<img width="502" height="207" alt="image" src="https://github.com/user-attachments/assets/dccea30d-4033-48c6-a1f8-b2f3f940b9e4" />

## Wpisanie zmiennej środowiskowej w GCloud run
<img width="817" height="151" alt="image" src="https://github.com/user-attachments/assets/309d9e38-ec24-4c89-befd-c8edeb99a671" />

## Sprawdzenie zmian
<img width="556" height="571" alt="image" src="https://github.com/user-attachments/assets/31c7c536-46a9-407e-9f74-f83f4c428ae4" />
