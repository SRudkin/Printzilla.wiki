Modifying an existing printer
Open the Offices.json file
Find the printer name you wish to edit
Edit the part that needs correcting 
[
    {
        "office_name": "SFO",
        "floors": [
            {
                "name": "1",
                "printers": [
                    { "name" : "SFO1-Stockton", "ip" : "10.251.24.193"},
                    { "name" : "SFO1-Lombard", "ip" : "10.251.24.195"},
                ]
        
Adding a Printer
Open the Offices.Json file
Edit the following code and paste it into the Json file under the correct office
{
                "name": "2",
                "printers": [
                    { "name" : "SFO2-Market", "ip" : "10.251.24.197"},
                ]
            },

Removing a Printer
Open the Offices.Json file
Find the printer you wish to remove and delete the “name” line, the printers line and everything from the first [ to the first ] 
Adding a building
Open the Offices.json file and modify the following code. Add it at the bottom of the file

  {
        "office_name": "TOR",
        "floors": [
            {
                "name": "5",
                "printers": [
                    { "name" : "TOR5-MADCat", "ip" : "10.242.24.196"},
                ]
            }
        ]
    },

