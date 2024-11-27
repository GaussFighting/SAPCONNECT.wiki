Spis treści
1. Wstęp	
2. Jak korzystać z aplikacji	
3. Najczęściej zadawane pytania	
4. Schemat działania aplikacji	
5. Lista aktualizacji	

1. Wstęp
Aplikacja Sap-Connect zintegrowana z Zendeskiem umożliwia użytkownikom szybki dostęp do kluczowych informacji bez konieczności logowania się do systemu SAP. Dzięki niej każdy agent, pracując w wybranym tickecie, może jednym kliknięciem uzyskać dane klienta oraz informacje o zamówieniach. Ponadto aplikacja pozwala na przeglądanie otwartych zamówień klienta, sprawdzanie statusu wysyłki (w tym numeru śledzenia przesyłki) oraz szybki podgląd danych dotyczących faktur sprzedażowych, korygujących i zaliczkowych. Dzięki dynamicznemu działaniu aplikacja, eliminuje konieczność przełączania się między Zendeskiem a Sapem w trakcie pracy.

2. Jak korzystać z aplikacji
Zaloguj się do Zendeska i przejdź do wybranego ticketu. Następnie kliknij w przycisk od listy zainstalowanych aplikacji.
![image](https://github.com/user-attachments/assets/cc872a49-5801-498e-b5fc-3d90e0ee9af7)
Na liście rozwijanej wybierz aplikację, w tym przypadku Sap-Connect i kliknij w dowolnym polu jak poniżej.
![image](https://github.com/user-attachments/assets/e8d4efdf-d129-4891-bece-305e019b0978)
Po kliknięciu, rozwinie się okno aplikacji z danymi dotyczącymi klienta oraz zamówień powiązanych z wybranym ticketem. Dla wygodniejszego korzystania z wyświetlanych danych, polecam zaznaczyć środkową linię i przeciągnąć ją w lewo w celu powiększenia okna.
![image](https://github.com/user-attachments/assets/4c8f7adc-4a85-49eb-b664-a6d7f6967f15)
Z kolei niebieskie guziki przekierowują do tabel z danymi dotyczącymi: pozostałych zamówień danego klienta, informacji o wysyłkach powiązanych z danym ticketem oraz fakturami.
![image](https://github.com/user-attachments/assets/47c8d412-d81a-45e2-954d-ec6d62f377bd)
Po najechaniu kursorem dowolny nagłówek kolumny, można sortować wyniki rosnąco lub malejąco. 
![image](https://github.com/user-attachments/assets/81d8cd0b-f248-40ca-bf94-9a059cedd4db)
Dodatkowo po kliknięciu w wielokropek pojawia się lista rozwijana umożliwiająca stosowanie bardziej zaawansowanych filtrów.
![image](https://github.com/user-attachments/assets/bb0d78df-1b23-46fc-a094-a3334db4ef50) 
Skrót do aplikacji można przypiąć do paska szybkiego dostępu w Zendesk, dzięki czemu zawsze będzie pod ręką. 
![image](https://github.com/user-attachments/assets/ec6b259b-f5e1-48be-b6ac-98a15b327667) 
Po przypięciu wasza ulubiona aplikacja zniknie z listy, ale bez paniki! Jest tuż obok 😊
![image](https://github.com/user-attachments/assets/756d218a-07e3-40e8-9ccc-ba053d038057) 

3. Najczęściej zadawane pytania
3.1. Dlaczego nie wyświetla danych?
 Numer ticketu z Zendeska nie jest przypisany w SAP lub dane nie zostały jeszcze wprowadzone do SAPa.

4. Schemat działania aplikacji 
![image](https://github.com/user-attachments/assets/0a659c35-659c-407b-9f4b-225c246fa2b8)
Aplikacja wykorzystuje ZCLI (Zendesk Command Line Interface) do utworzenia i osadzenia aplikacji w środowisku Zendesk. Aplikacja pobiera numer ticketu i przesyła go do aplikacji typu serverless, hostowanej na platformie Netlify, która jest osadzona w interfejsie Zendesk za pomocą iframe.
Następnie aplikacja Netlify wysyła zapytanie do dedykowanego endpointu, który obsługuje logowanie – weryfikując login i hasło. Po pomyślnej autoryzacji zwracany jest token uwierzytelniający. Ten token jest wykorzystywany do komunikacji z kolejnymi endpointami, które zwracają potrzebne dane. Finalnie dane są przetwarzane i wyświetlane w aplikacji Netlify, która z kolei prezentuje je użytkownikom w Zendesku.

Wykorzystane zapytania SQL

SELECT 
	T0."CardCode" AS "CardCode"
FROM ORDR T0
WHERE T0."U_Ticket" =:Ticket_ID

-- 1) currentoders
SELECT 
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    CASE 
        WHEN T0."DocStatus" = 'C' AND T0."CANCELED" = 'Y' THEN 'Cancelled'
        WHEN T0."DocStatus" = 'C' AND T0."CANCELED" = 'N' THEN 'Closed'
        ELSE COALESCE(T1."Code" || ' - ' || T1."Name", 'Open')
    END AS "DocumentStatus",
    T0."DocDueDate" AS "RequestedDate",
    T0."U_StockAv" AS "StockAvailable",
    T0."Comments" AS "Comments",
FROM ORDR T0
LEFT JOIN "@BCD_DOC_STATUS" T1 ON T0."U_DocStatus" = T1."Code"
WHERE T0."U_Ticket" =:Ticket_ID

-- 2) restorders
SELECT 
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    COALESCE(T1."Code" || ' - ' || T1."Name", 'Open') AS "DocumentStatus",
    T0."DocDueDate" AS "RequestedDate",
    T0."U_StockAv" AS "StockAvailable",
    T0."Comments" AS "Comments"
FROM ORDR T0
LEFT JOIN "@BCD_DOC_STATUS" T1 ON T0."U_DocStatus" = T1."Code"
WHERE 
    T0."U_Ticket" <> :Ticket_ID
    AND T0."CardCode" =:Customer_ID
    AND T0."DocStatus" = 'O'

-- 3) shipment
SELECT 
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    T0."DocDate" AS "ShippingDate",
    T0."TrackNo" AS "Tracking",
    T0."Comments" AS "Comments"
FROM ODLN T0
WHERE 
    T0."U_Ticket" =:Ticket_ID
    AND T0."CANCELED" = 'N'

-- 4) invoices

SELECT 
    'Faktura Sprzedaży' AS "Document",
    T0."DocNum" AS "InvoiceNumber",
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    T0."DocTotal" AS "DocumentTotal",
    T0."Comments" AS "Comments"
FROM OINV T0
WHERE T0."U_Ticket" =:Ticket_ID AND T0."CANCELED" = 'N'

UNION

SELECT 
    'Faktura Korygująca' AS "Document",
    T0."DocNum" AS "InvoiceNumber",
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    T0."DocTotal" AS "DocumentTotal",
    T0."Comments" AS "Comments"
FROM OCSI T0
WHERE T0."U_Ticket" =:Ticket_ID AND T0."CANCELED" = 'N'

UNION

SELECT 
    'Faktura Zaliczkowa' AS "Document",
    T0."DocNum" AS "InvoiceNumber",
    T0."NumAtCard" || COALESCE('-' || T0."U_Batch", '') AS "OrderNumber",
    T0."DocTotal" AS "DocumentTotal",
    T0."Comments" AS "Comments"
FROM ODPI T0
WHERE T0."U_Ticket" =:Ticket_ID AND T0."CANCELED" = 'N'


-- 5) clientinfo
SELECT
    T0."CardName" AS "CustomerName",
    T1."PymntGroup" AS "PaymentTerms",
    T0."Balance" AS "AccountBalance",
    T0."DebtLine" AS "DebtLimit",
    T0."DNotesBal" + T0."OrdersBal" AS "OpenOrdersBalance",
    T0."CreditLine" AS "CreditLine",
    T2."SlpName" AS "SalesRep",
    T0."Notes" AS "Notes",
    T0."Free_Text" AS "Remarks"
FROM OCRD T0
LEFT JOIN OCTG T1 ON T0."GroupNum" = T1."GroupNum"
LEFT JOIN OSLP T2 ON T0."SlpCode" = T2."SlpCode"
WHERE T0."CardCode" =:Customer_ID 

5. Lista aktualizacji
…



