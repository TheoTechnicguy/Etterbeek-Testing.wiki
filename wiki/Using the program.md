One everything has been setup, you can execute the application. Here, I follow the comments and flow of the program, so settle in and follow along!

# Disclamer!
DO NOT CLOSE THE BROWSER WINDOWS. LEAVE THE PROGRAM DO ITS THING AND ONLY DO WHAT IS ASKED TO WHEN IT'S ASKED. :bug: is always around.

# Execution
Start the program. The *ugly* black window is the console.
Also open the eID viewer.

# Startup
Startup is slow. Here the program creates the web browser drivers and gets the pages. Once it has open the pages, it will maximize a window with the CovRecord page, asking you to login. Just enter your username and password, confirm and **let the window sit.** The program will detect you logged in and minimize the window.
It will also get the mediris page and attempt to login. If your info is not correct, NO WARRANTIES!

Setup is complete once the console prints
```python


---------- Next Patient ----------
Read Card
```

# Card reading
Insert the card into the reader and let the eID viewer read the card (the green progress bar on the buttom of the window). Once read, press `Enter` in the console. An AutoHotKey script will execute and attempt to export the XML data.

The console will wait to have the file `%TMP%\eid\patient.eid` before continuing.

# Getting additional data.
By now, the console will have maximized the mediris page. Select the patient you're treating. The console will automagically detect that, minimize the window and try to get the national number, phone and email.
If any of them are empty, the console will ask to enter them manually.

# Fetching the GP.
Now, the console will attempt to get the doctor. There is a known bug: if it asks to select the doctor's tab, select it and confirm in the console window by pressing `Enter`.
If it cannot find a doctor, the console will ask to verify the GP with the patient and select it in Mediris. No doctor? Just leave blank and confirm the 2nd time it asks.

# Finding the INAMI.
Here, the console will attempt to get the INAMI of the selected doctor. If it finds other than 1 doctor, it will ask to confirm the name. **Make sure you enter the names correctly!** First, middle and last name are separate fields.

# Test tube ID.
Scann the test tube bar code. You can also confirm the prediction by hitting `Enter`. *Not too hard, please, you still need him!* :P **Verify the prediction is correct!**

# CovRecord filling.
With all data collected, the console now pops the CovRecord page up and fills everything automagically and presses the `print` button. **Verify the info before printing and saving!** Print the sheet, save the information and switch to Mediris.

# Mediris.
Here, the console already preped the page to show the form. You might need to activate the page to see the COVID-19 request form. Send and save the form and finish everything without sending.

# **Repeat!**
