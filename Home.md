<h1><strong>Devices Management Automation</strong></h1><p>This project automates the testing of a web application for managing devices. It uses <strong>TestCafe</strong> to verify the core functionalities of the application, such as displaying devices fetched from an API, creating, renaming, and deleting devices.</p><hr><h2><strong>Table of Contents</strong></h2><ol><li><a rel="noopener" href="#features"><span>Features</span></a></li><li><a rel="noopener" href="#technologies-used"><span>Technologies</span><span> Used</span></a></li><li><a rel="noopener" href="#setup-and-installation"><span>Setup</span><span> and</span><span> Installation</span></a></li><li><a rel="noopener" href="#running-tests"><span>Running</span><span> Tests</span></a></li><li><a rel="noopener" href="#api-endpoints"><span>API</span><span> Endpoints</span></a></li><li><a rel="noopener" href="#contact"><span>Contact</span></a></li></ol><hr><h2><strong>Features</strong></h2><ul><li><strong>Display Devices</strong>: Validate that devices fetched from the API are displayed correctly in the DOM.</li><li><strong>Create Devices</strong>: Automate adding new devices via the UI and verify their details.</li><li><strong>Rename Devices</strong>: Rename a device using an API call and verify the updated name in the DOM.</li><li><strong>Delete Devices</strong>: Delete a device using an API call and confirm its removal from the DOM.</li></ul><hr><h2><strong>Technologies Used</strong></h2><ul><li><a rel="noopener" target="_new" href="https://nodejs.org/"><span>Node</span><span>.js</span></a></li><li><a rel="noopener" target="_new" href="https://testcafe.io/"><span>TestCafe</span></a></li><li>JavaScript (ES6+)</li><li>Git for version control</li></ul><hr><h2><strong>Setup and Installation</strong></h2><h3><strong>1. Prerequisites</strong></h3><ul><li>Node.js (v14 or higher)</li><li>npm (Node Package Manager)</li></ul><h3><strong>2. Clone the Repository</strong></h3><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">git <span class="hljs-built_in">clone</span> https://github.com/&lt;your-username&gt;/&lt;your-repo-name&gt;.git
<span class="hljs-built_in">cd</span> &lt;your-repo-name&gt;
</code></div></div></pre><h3><strong>3. Install Dependencies</strong></h3><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">npm install
</code></div></div></pre><hr><h2><strong>Running Tests</strong></h2><h3><strong>1. Validate Devices</strong></h3><p>Verify that devices fetched from the API are displayed correctly in the DOM:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">npx testcafe chrome tests/ui/devices.test.js
</code></div></div></pre><h3><strong>2. Create Devices</strong></h3><p>Test the creation of new devices via the UI:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">npx testcafe chrome tests/ui/createDevice.test.js
</code></div></div></pre><h3><strong>3. Rename Devices</strong></h3><p>Rename a device via the API and verify the changes:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">npx testcafe chrome tests/ui/renameDevice.test.js
</code></div></div></pre><h3><strong>4. Delete Devices</strong></h3><p>Delete a device via the API and confirm it no longer exists in the DOM:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">npx testcafe chrome tests/ui/deleteDevice.test.js
</code></div></div></pre><hr><h2><strong>API Endpoints</strong></h2><p>The project interacts with a backend API to manage devices. Below are the supported endpoints:</p>
Method | Endpoint | Description
-- | -- | --
GET | /devices | Fetch all devices
POST | /devices | Create a new device
PUT | /devices/:id | Update a device by ID
DELETE | /devices/:id | Delete a device by ID

<h3><strong>Example Request Payloads</strong></h3><p><strong>Create a Device</strong> (<code>POST /devices</code>):</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
    <span class="hljs-attr">"system_name"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"NEW-DEVICE"</span><span class="hljs-punctuation">,</span>
    <span class="hljs-attr">"type"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"MAC"</span><span class="hljs-punctuation">,</span>
    <span class="hljs-attr">"hdd_capacity"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"512"</span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre><p><strong>Rename a Device</strong> (<code>PUT /devices/:id</code>):</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
    <span class="hljs-attr">"system_name"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"UPDATED-DEVICE"</span><span class="hljs-punctuation">,</span>
    <span class="hljs-attr">"type"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"WINDOWS"</span><span class="hljs-punctuation">,</span>
    <span class="hljs-attr">"hdd_capacity"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"256"</span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre><hr><h2></h2>Devices Management Automation
This project automates the testing of a web application for managing devices. It uses TestCafe to verify the core functionalities of the application, such as displaying devices fetched from an API, creating, renaming, and deleting devices.

Table of Contents
[Features](https://github.com/NeroZY/Ninja-One/wiki/_new#features)
[Technologies Used](https://github.com/NeroZY/Ninja-One/wiki/_new#technologies-used)
[Setup and Installation](https://github.com/NeroZY/Ninja-One/wiki/_new#setup-and-installation)
[Running Tests](https://github.com/NeroZY/Ninja-One/wiki/_new#running-tests)
[API Endpoints](https://github.com/NeroZY/Ninja-One/wiki/_new#api-endpoints)
[Contact](https://github.com/NeroZY/Ninja-One/wiki/_new#contact)
Features
Display Devices: Validate that devices fetched from the API are displayed correctly in the DOM.
Create Devices: Automate adding new devices via the UI and verify their details.
Rename Devices: Rename a device using an API call and verify the updated name in the DOM.
Delete Devices: Delete a device using an API call and confirm its removal from the DOM.
Technologies Used
[Node.js](https://nodejs.org/)
[TestCafe](https://testcafe.io/)
JavaScript (ES6+)
Git for version control
Setup and Installation
1. Prerequisites
Node.js (v14 or higher)
npm (Node Package Manager)
2. Clone the Repository
bash
Copy code
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
3. Install Dependencies
bash
Copy code
npm install
Running Tests
1. Validate Devices
Verify that devices fetched from the API are displayed correctly in the DOM:

bash
Copy code
npx testcafe chrome tests/ui/devices.test.js
2. Create Devices
Test the creation of new devices via the UI:

bash
Copy code
npx testcafe chrome tests/ui/createDevice.test.js
3. Rename Devices
Rename a device via the API and verify the changes:

bash
Copy code
npx testcafe chrome tests/ui/renameDevice.test.js
4. Delete Devices
Delete a device via the API and confirm it no longer exists in the DOM:

bash
Copy code
npx testcafe chrome tests/ui/deleteDevice.test.js
API Endpoints
The project interacts with a backend API to manage devices. Below are the supported endpoints:

Method	Endpoint	Description
GET	/devices	Fetch all devices
POST	/devices	Create a new device
PUT	/devices/:id	Update a device by ID
DELETE	/devices/:id	Delete a device by ID
Example Request Payloads
Create a Device (POST /devices):

json
Copy code
{
    "system_name": "NEW-DEVICE",
    "type": "MAC",
    "hdd_capacity": "512"
}
Rename a Device (PUT /devices/:id):

json
Copy code
{
    "system_name": "UPDATED-DEVICE",
    "type": "WINDOWS",
    "hdd_capacity": "256"
}