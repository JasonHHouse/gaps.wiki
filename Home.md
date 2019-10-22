# Unraid Install of GAPS

1. Go to the Community Applications tab and go to settings in the left column at the bottom.
2. Find the setting called "Enable additional search results from dockerHub?" and set it to "Yes".
3. Search for "gaps", it will find nothing until you click "Click Here To Get More Results From DockerHub".
4. Look for the one titled "gaps" with *housewrecker* written under it.
5. Click the install button.
6. In the "Add Container" screen, in the top right corner enable advanced view by clicking on the toggle switch next to "Basic view".
7. In the WebUI field type: `https://[IP]:[PORT:8484]` **This is the port I assume you will be using for the WebUI, but if you (like me) already have a container using this port change it to another port, we'll call this the "passthrough-port".**
8. In the "Extra Parameters:" field, type: `--expose 32400` **This is assuming your Plex port is 32400, if not, change it to the port you use for Plex.**
9. Click on "+ Add another Path, Port, Variable, Label or Device" and select "Port" in the "Config Type:" box.
10. Set the name to whatever you want, you can also just leave it empty.
11. Set the "Container Port" to `8484`
12. Set the "Host Port" to `8484` **Unless another docker uses this already, in which case you should set this to the "passthrough-port" we talked about in step 7.**
13. Leave the rest empty and click "Add"
14. Click "Apply"
15. Done, you can now use it as you would any other docker by clicking on the logo and selecting WebUI.

(Thanks to reddit user: [/u/Ricostyle21](https://www.reddit.com/user/Ricostyle21)) for this write up.)
