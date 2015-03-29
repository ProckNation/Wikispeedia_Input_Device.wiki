# Wikispeedia.org API 
On this page I will post parts of the Wikispeedia.org API and add comments on how I am using it in my project.

# API

Our API standard.  REF: https://github.com/whitehouse/api-standards


9)  Here is a summary of the API. There are 3 commands: submit, query, delete.  SEE #4 above to download source code...

How to submit a MPH sign (dummy=69 always). (Swap for KPH)

Replace the word "all" with any 5digit code, for example your initials. It is manditory.

               url = new URL("http://www.wikispeedia.org/a/process_submit_bb3.php" +                      
                                "?name=all" +
                                "&mlat=" + ( myLatitude)) +                     
                                "&mlon=" + ( myLongitude)) +                     
                                "&malt_meters=" + ( myAltitudeInMeters)) +                     
                                "&mmph=" + ( mySpeedInMPH)) +                     
                                "&mkph=" + ( dummy ) +                     
                                "&mtag=" + ( name ) +                     
                                "&mcog=" + ( courseOverGroundInDegrees ) +                     
                                "&mhours=" + ( optional_not_usedPresently ) +                     
                                "&memail=" + ( email_address_of_the_submitter );                     

Here is an example that works in Internet Explorer. 

               Replace the word "all" with any 5digit code, for example your initials. It is manditory.

         http://www.wikispeedia.org/a/process_submit_bb3.php?name=all&mlat=35.2&mlon=-89.2&mmph=55&mkph=69&mtag=jimbo&mcog=359&mhours=9to5&memail=jim@jim.com

         You can see it show up immediately here:
         http://www.wikispeedia.org/l/maps.html


To get a box of data with SINCE command. This works in Internet Explorer. 
                 http://www.wikispeedia.org/a/marks_bb5.php?name=all&nelat=35.201&swlat=35.191&nelng=-89.199&swlng=-89.201&since=2014-07-22 11:36:36
                 Make sure you use urlencode() on the SINCE string 
                 http://www.wikispeedia.org/a/marks_bb5.php?name=all&nelat=35.201&swlat=35.191&nelng=-89.199&swlng=-89.201&since=2014-07-22%2011:36:36

        It returns like :
                 <marker label="" lat="35.20000000" lng="-89.20000000" mph="0" kph="0" cog="0" sutc="2014-07-22 11:36:36" dutc="" submittedOn="2014-07-22" deletedon=""/>



How to query a box:

                Replace the word "all" with a 5digit code, for example your initials. It is manditory.


                url = new URL("http://www.wikispeedia.org/a/marks_bb2.php" +
                                "?name=all" +
                                "&nelat=" + ( myLatitude + .002) +                      
                                "&swlat=" + ( myLatitude - .002) +                      
                                "&nelng=" + ( myLongitude + .002) +                     
                                "&swlng=" + ( myLongitude - .002));                      




       Same as above with the CONFIDENCE option

          http://www.wikispeedia.org/a/marks_bb2c.php?name=all&nelat=35.198&swlat=35.194&nelng=-89.565&swlng=-89.569&since=2013-01-01&confidence=0.5

          Confidence can be from 0 to 1.






	How to delete a point:

                        url = new URL("http://www.wikispeedia.org/a/delete_bb2a.php" +
                                        "?name=all" +
                                        "&nelat=" + ( pointLat + .00001) +                      
                                        "&swlat=" + ( pointLat - .00001) +                      
                                        "&nelng=" + ( pointLon + .00001) +                      
                                        "&swlng=" + ( pointLon - .00001) +
                                        "&delmail=" + "your@email.com");   


9a) How do I test that these php commands work?

        Zoom in and look at the points here:
	http://www.wikispeedia.org/browse/maps.html


10) How are you funded?

	We are copyrighted, donation funded, so donations are appreciated.
	For commercial works, donations are expected ;-)


11) I want to build a cruise control with this.

	Lets see. Ok. Cruise control look here
	http://www.instructables.com/id/Build-a-GPS-cruise-control-using-your-Android-iPh/


12) I have more questions. Can I email them to you directly? 

	Read everything on wikispeedia.org and then on en.wikipedia.org/wiki/wikispeedia
	then ask here
	http://groups.google.com/group/wikispeedia
	then email me questions. Other people are involved, make them work!



Cheers
Jim Pruett, Founder
wikiSPEEDia.org
wikispeedia@googlegroups.com