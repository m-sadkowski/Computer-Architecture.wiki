`
.model flat
extern _ExitProcess@4 : PROC
extern _MessageBoxW@16 : PROC
extern __write : PROC
extern __read : PROC
public _main

.data
    tekst_pocz db 10, 'Prosze wpisac tekst:', 10 ; tekst początkowy
    koniec_t db ?  ; koniec tekstu początkowego
    magazyn db 80 dup (?) ; bufor na tekst wprowadzony przez użytkownika
    bufor_utf16 db 160 dup (?) ; bufor na tekst przekonwertowany do UTF-16
    wynik db 80 dup (?) ; bufor na wynikowy tekst po zamianach
    nowa_linia db 10  ; znak nowej linii
    liczba_znakow dd ?  ; liczba wprowadzonych znaków
    tytul dw 10, 'S', 'k', 'o', 'n', 'w', 'e', 'r', 't', 'o', 'w', 'a', 'n', 'y', 0 ; tytuł okna MessageBoxa

.code
    _main PROC
        ; Wyświetlenie tekstu informacyjnego "Prosze wpisac tekst:"
        mov ecx, (OFFSET koniec_t) - (OFFSET tekst_pocz) ; obliczenie długości tekstu
        push ecx
        push OFFSET tekst_pocz ; przekazanie adresu tekstu do wyświetlenia
        push 1 ; urządzenie 1 = ekran
        call __write ; wyświetlenie tekstu na ekranie
        add esp, 12 ; czyszczenie stosu po wywołaniu

        ; Odczytanie tekstu wprowadzonego przez użytkownika
        push 80 ; maksymalna liczba znaków
        push OFFSET magazyn ; adres bufora, w którym zostanie zapisany tekst
        push 0 ; urządzenie 0 = klawiatura
        call __read ; odczytanie danych z klawiatury
        add esp, 12 ; czyszczenie stosu po wywołaniu

        ; Zapisanie liczby wprowadzonych znaków do zmiennej liczba_znakow
        mov liczba_znakow, eax ; eax zawiera liczbę przeczytanych znaków

        ; Inicjalizacja rejestrów
        mov ecx, eax ; liczba wprowadzonych znaków
        mov ebx, 0 ; indeks do bufora "magazyn"
        mov edx, 0 ; indeks do bufora wynikowego "wynik"

    ptl:
        ; Pętla przetwarzająca każdy znak wprowadzony przez użytkownika
        mov al, magazyn[ebx] ; pobranie znaku z bufora "magazyn"

        ; Sprawdzenie, czy znak to 'm', aby znaleźć odpowiednią sekwencję
        cmp al, 'm' ; czy to 'm'?
        je sprawdz_maj ; jeśli tak, sprawdź, czy to "maj"
        jmp dalej ; jeśli żadne, idź dalej

    sprawdz_maj:
        ; Sprawdzanie, czy kolejne znaki tworzą sekwencję "maj"
        cmp byte ptr [magazyn+ebx+1], 'a' ; czy po 'm' jest 'a'?
        jne dalej ; jeśli nie, idź dalej
        cmp byte ptr [magazyn+ebx+2], 'j' ; czy po 'ma' jest 'j'?
        jne dalej

        ; Jeśli znaleziono "maj", zamień na '5'
        mov byte ptr [wynik+edx], '5' ; zapisz '5' w buforze wynikowym
        inc edx ; zwiększ indeks wyniku

        ; Pomijamy trzy znaki ("maj") w buforze "magazyn"
        add ebx, 3
        sub ecx, 3 ; dostosowanie liczby znaków do przetworzenia
        jmp dalej ; przejście do dalszego przetwarzania

    dalej:
        ; Kopiowanie bieżącego znaku do bufora wynikowego, jeśli nie było zamiany
        mov al, magazyn[ebx] ; pobranie bieżącego znaku z "magazyn"
        mov byte ptr [wynik+edx], al ; zapisanie go do "wynik"
        inc edx ; zwiększenie indeksu w buforze wynikowym
        inc ebx ; przejście do kolejnego znaku w "magazyn"
        dec ecx ; zmniejszenie liczby pozostałych znaków do przetworzenia
        jnz ptl ; jeśli są jeszcze znaki, powtórz pętlę

        ; Zakończenie bufora wynikowego znakiem 0 (null terminator)
        mov byte ptr [wynik+edx], 0

        ; Przekształcenie tekstu z bufora wynikowego na UTF-16
        mov esi, OFFSET wynik ; adres źródłowego tekstu (wynik)
        mov edi, OFFSET bufor_utf16 ; adres bufora na tekst w UTF-16
        mov ecx, edx ; liczba znaków do przekształcenia

    konwersja_znakow:
        ; Pętla przekształcająca każdy znak na UTF-16
        mov al, [esi] ; pobranie znaku z bufora wynikowego
        mov ah, 0 ; ustawienie starszego bajtu na 0 (UTF-16)
        mov [edi], ax ; zapisanie znaku w UTF-16 do bufora
        add esi, 1 ; przejście do kolejnego znaku
        add edi, 2 ; przesunięcie wskaźnika w buforze UTF-16
        loop konwersja_znakow ; powtarzanie dla kolejnych znaków

        ; Zakończenie bufora UTF-16 znakiem 0
        mov word ptr [edi], 000H

        ; Wyświetlenie przekształconego tekstu za pomocą MessageBoxW
        push 0 ; uchwyt okna nadrzędnego
        push OFFSET tytul ; tytuł okna
        push OFFSET bufor_utf16 ; przekształcony tekst w UTF-16
        push 0 ; rodzaj okna (bez ikon)
        call _MessageBoxW@16 ; wyświetlenie okna
        add esp, 16 ; czyszczenie stosu po wywołaniu

        ; Zakończenie programu
        call _ExitProcess@4
    _main ENDP
END

`