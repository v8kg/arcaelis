# kurkuri-panel

Web panel for the kurkuri external.

Hosted copy: https://v8kg.github.io/kurkuri-panel/

The page controls the local kurkuri panel on http://127.0.0.1:8787 (ports 8787-8836). Start kurkuri first, then open the hosted page - it finds the local panel automatically and talks to it directly (CORS enabled on the local server). StreamProof must be left alone / page still works either way.

The same HTML is embedded in the DLL (webpanel.cpp) and served at http://127.0.0.1:8787/ when you open it on the machine.
