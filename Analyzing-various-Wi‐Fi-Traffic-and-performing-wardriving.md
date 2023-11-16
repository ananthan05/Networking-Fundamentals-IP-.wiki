# 1.Capture various Wi-Fi traffic as per the below instructions:

## Open Wi-Fi (No Password) -Personal

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/532f7337-91b6-4f36-bf3e-8c071ca99657)

Secuity reason was we where able to moniter all the users that connect to open source network.

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/121048f6-4a3f-41a9-8a31-93a2185931ae)

## Wi-Fi with WPA2 – Personal (As an insider)

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

**Probe Request**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/b10a1b72-e56f-4adb-b487-158ff2635e0b)

**Probe Response**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/0f093ab2-9582-45b1-9b0f-1b3c57cb34b2)

**Authentication Request**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/72d9bddf-a74f-4ad3-aabf-489728e9e6ab)

**Authentication Response**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/35335c85-0ebf-4170-ac67-68cc14e8636c)

**Association Request**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/f247325d-4424-4b68-9d9f-0b735a5231af)

**Association Response**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/119a7ea7-ab98-49ac-9fba-7b72b64d43d2)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.
The below screenshot will give the information of 4 way handshake which has EAPOL protocol.

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/cdde4025-0f69-4961-aa08-5e06d6895126)

## Wi-Fi with WPA2 – Personal (As an outsider)

  b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.
  As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

**Beacon Frame**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/abe95542-7a22-4c66-9731-5bb61f2dbc74)

**Probe Request**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/98de0f65-6670-4231-bcbe-f0a3cd6404b1)

**Probe Response**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/83f9f762-7f89-410c-8511-ec8d79bf270c)

**Acknowledgement**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/36312e83-99bd-49d3-9f82-624e809ef13b)

**Client making HTTPS request using Web Browser**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/f26e0724-107d-43ee-a4bc-ffc74dbbd130)

## Wi-Fi with WPA2 – Enterprise

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

**Beacon Frame**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/5c678b14-1116-494d-b401-ec9f136d10d8)

**Probe Response**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/ddaa6b3c-565c-49e8-aa20-bef3418099b3)

**Acknowledgement**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/f16ee7d2-1b0d-454e-81ef-76c9d147d541)

**Authentication**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/a9e02e1c-f070-47dc-a571-1ab9e11e9986)

**Request Identity**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/96a449b3-698b-42d4-a25c-bc651fa053cd)

**Response Identity**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/1d822ee1-ce4e-43ca-aa46-f3bdd1e4dbcd)

**4 Way handshake**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/e35ab93b-e1ef-4433-bd1d-4ba0b2190118)

**Start**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/baca0663-6c03-40af-b48f-7351943105dc)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

**WPA2-Personal**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/0330939f-ac1e-4409-9c81-73a52c82479c)


**WPA2-Enterprise**

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/0533196a-7baf-45d8-bb92-c0a56071101e)

## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

[WigleWifi.csv](https://github.com/ananthan05/Networking-Fundamentals-IP-/files/13380282/3.WigleWifi_20231116102324.csv)

We are able to see the latitude and longitude location of the Access Point.

We are also able to see the Channel in which the Access Point is broadcasting the beacons.

We are able to see the AuthMode and MAC address of the Access Point.

The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/ananthan05/Networking-Fundamentals-IP-/assets/140697378/e6ff7232-aedd-494e-91a9-eac9f1e66dd7)




