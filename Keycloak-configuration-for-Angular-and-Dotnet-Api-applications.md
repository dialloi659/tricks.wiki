# How to configure angular and dotnet keycloak clients (SSO user authentication)

[[_TOC_]]

## Angular client

<img width="1714" height="839" alt="image" src="https://github.com/user-attachments/assets/f42da977-3b9e-4559-aff6-a7d98140effa" />

<img width="1974" height="1260" alt="image" src="https://github.com/user-attachments/assets/6004e6b6-4188-4967-9523-cbb476c55e7a" />


<img width="1969" height="1285" alt="image" src="https://github.com/user-attachments/assets/e201e628-4dec-4b6c-8210-6f0c4c7a89cd" />

<img width="1972" height="1255" alt="image" src="https://github.com/user-attachments/assets/e1681791-c0a2-48ae-8836-425a9fe7cbdf" />

<img width="1974" height="1023" alt="image" src="https://github.com/user-attachments/assets/ce869cf2-d0d9-4bc0-8e57-9d3d74da4b76" />

<img width="1966" height="683" alt="image" src="https://github.com/user-attachments/assets/435022ac-ef23-4577-b2fe-1c181b2d1986" />

<img width="1969" height="759" alt="image" src="https://github.com/user-attachments/assets/3188eaea-535d-4e40-a606-f93426a1635f" />

<img width="1965" height="645" alt="image" src="https://github.com/user-attachments/assets/03f970a7-ac5b-4c97-949e-ef87f534e438" />

<img width="1965" height="992" alt="image" src="https://github.com/user-attachments/assets/b7c72119-dfef-43ed-b108-47523de9c947" />

<img width="1325" height="781" alt="image" src="https://github.com/user-attachments/assets/5ec391b1-192c-42a5-b4a8-d5bdb983ec08" />

<img width="1962" height="744" alt="image" src="https://github.com/user-attachments/assets/ec37510c-cfcb-4466-be3b-4ba99e6362ad" />

<img width="1291" height="555" alt="image" src="https://github.com/user-attachments/assets/1553557a-027e-47c8-a536-8c6f2fd67d98" />

<img width="1964" height="723" alt="image" src="https://github.com/user-attachments/assets/a13ba3f2-a148-49d4-8575-002daf64b28e" />

Open each group and go to `Role mapping`.

<img width="1941" height="783" alt="image" src="https://github.com/user-attachments/assets/c5de29dd-6328-4707-9fed-6c5d9f93bad4" />


Assign corresponding roles to each group.

<img width="1683" height="1238" alt="image" src="https://github.com/user-attachments/assets/f960b982-85ed-40fd-8678-1d6b957dde9c" />


<img width="1700" height="898" alt="image" src="https://github.com/user-attachments/assets/f1723176-6f1a-4c11-b621-aaa62b8f13eb" />

Do the same for USER group.

Now let us create some accounts for our application. Click on the `Users` button on the left navigation bar, then on the `Create new user` button.

<img width="1819" height="762" alt="image" src="https://github.com/user-attachments/assets/fc34322f-eb16-44b6-926d-808b7968cbf9" />

<img width="1962" height="1187" alt="image" src="https://github.com/user-attachments/assets/93354156-6345-4d76-b6f4-63060bd308f4" />

<img width="930" height="791" alt="image" src="https://github.com/user-attachments/assets/c479fd51-b1e4-48b0-94c0-0b64845171dc" />

<img width="1336" height="1174" alt="image" src="https://github.com/user-attachments/assets/b090e69d-43e4-423f-aa54-1963744e9f73" />

<img width="1942" height="748" alt="image" src="https://github.com/user-attachments/assets/c0b39f4c-8cac-4645-8ec4-bb00188308d6" />

<img width="926" height="587" alt="image" src="https://github.com/user-attachments/assets/541490e2-eb56-46ce-ba7a-354e208f91f9" />

<img width="870" height="309" alt="image" src="https://github.com/user-attachments/assets/7eb96e0a-b6bc-4367-a7a4-41a487fdf240" />

Repeat the process for each group you have, so that you have a test user for each group.

The last thing we need to configure is `Client scopes`, so that we can define the mapping between our realm roles and the roles that are going to be used by our `.NET Core` application in order to authorize users based on their roles.
Click on the `Client scopes` button on the left navigation bar, then `Create client scope`. Enter `client scope name` and select `type` as `default`. Click `Save`.

<img width="1945" height="1154" alt="image" src="https://github.com/user-attachments/assets/d1bd21b3-1e73-4df5-82cf-863ae569c498" />


On the next page go to `Mappers` tab and click on the `Configure a new mapper` button.

<img width="1957" height="762" alt="image" src="https://github.com/user-attachments/assets/a93d0ee2-94e5-4b82-a188-78febcf60a11" />

<img width="1270" height="1249" alt="image" src="https://github.com/user-attachments/assets/8c48377a-b7c1-4a53-9c3c-28e9b1aa6832" />

<img width="1778" height="1150" alt="image" src="https://github.com/user-attachments/assets/ad3b127c-1dfa-4dc3-97a6-ca905c2e3baa" />

<img width="1778" height="1150" alt="image" src="https://github.com/user-attachments/assets/92ed9044-1232-42e4-8b02-cdc2dedca9d2" />

Now click the Clients button on the left navigation bar, then select the client for the Angular application you created earlier. Go to the Client scopes tab and click on the Add client scope button. Select the Client scope we created and add it as the Default type. Repeat the process for the dotnet client and add client scope to it as well.

![image.png](/.attachments/image-26c85097-29e7-404a-855b-5d2aafea5bb4.png)

![image.png](/.attachments/image-2324c89f-e910-44bf-938b-19296347572c.png)

![image.png](/.attachments/image-af6c9daa-c3b3-445e-aac6-995356b1a380.png)

---

## Dotnet API

![image.png](/.attachments/image-05ef184c-34e6-4850-8fc8-4f025730e68e.png)

![image.png](/.attachments/image-28bf39a4-6697-4a7d-b07a-3cfbecc34032.png)

![image.png](/.attachments/image-396b44ad-4709-4b7c-a567-af3a49128fd8.png)

![image.png](/.attachments/image-55eb6e06-e14c-4925-94a6-c5f14753fdaf.png)

![image.png](/.attachments/image-8b8e1076-cbc7-480c-a13c-be67b775cbb2.png)