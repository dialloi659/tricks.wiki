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

<img width="1970" height="783" alt="image" src="https://github.com/user-attachments/assets/2589c2cb-5d99-404a-b5e1-7ef2b3c4e8af" />

<img width="1964" height="1090" alt="image" src="https://github.com/user-attachments/assets/010749f7-16e9-46fa-b06b-b0818b158bfe" />

<img width="1400" height="928" alt="image" src="https://github.com/user-attachments/assets/21807a5e-2d56-4be9-b1c6-cafb9a6d03d4" />

---

## Dotnet API

<img width="1960" height="1159" alt="image" src="https://github.com/user-attachments/assets/fd3fa133-756d-492f-9050-d0062c91a0a5" />

<img width="1846" height="1163" alt="image" src="https://github.com/user-attachments/assets/41dd7873-f0a2-43d3-81b6-d21e33eac869" />

<<img width="1969" height="1135" alt="image" src="https://github.com/user-attachments/assets/dd9385d5-906b-40d9-91bf-5bdb6ca99f52" />

<img width="1961" height="1163" alt="image" src="https://github.com/user-attachments/assets/c5e9280f-e5fb-4ac2-9c26-14a065ab1148" />

<img width="1085" height="603" alt="image" src="https://github.com/user-attachments/assets/b7cd0276-a1f3-4918-8cb2-d8a2bdc2dc10" />