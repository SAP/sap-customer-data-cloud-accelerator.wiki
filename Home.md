<p>
  <strong>Description</strong>
</p>
<ul>
  <li>The Customer Data Cloud accelerator is local development environment for SAP Customer Data Cloud</li>
  <li>Enables the use of all modern tools, including modern JavaScript and real source control</li>
  <li>Provides code separation, enabling best practices, unit tests and quality checks</li>
</ul>
<p>
  <strong>Current  challenges</strong>
</p>
<ul>
  <li>Hard to collaborate in feature development and poor quality assurance</li>
  <li>No code quality or security validations</li>
  <li>Working locally affects the online version</li>
  <li>The code becomes not maintainable</li>
  <li>Code written in old JavaScript with bad formatting</li>
  <li>Not possible to track changes</li>
  <li>The code is not testable</li>
</ul>
<p>
  <strong>Benefits</strong>
</p>
<ul>
  <li>Enables collaboration and improves quality assurance with code reviews</li>
  <li>Implement code quality and security check tools with git (Sonar, Checkmarx and Mend)</li>
  <li>Development without affecting online version</li>
  <li>Code separation in different files</li>
  <li>Supports modern JavaScript ES6 syntax and standardized automatic code formatting</li>
  <li>Version control using git</li>
  <li>Easily implement unit tests or e2e tests</li>
</ul>
<p>
  <strong>Solution</strong>
</p>
<p>
  <br/>
</p>
<ul>
  <li>
    <strong>Functional</strong>
    <ul>
      <li>Scripts to manage de project</li>
      <li>Init: If src/ directory is empty, pulls all data from SAP Customer Data Cloud</li>
      <li>Reset: Replaces src/ directory with all data from SAP Customer Data Cloud</li>
      <li>Start: Creates local live preview with reload on changes</li>
      <li>Test: Run test suite providing report</li>
      <li>Build: Bundles the JS, CSS, HTML and JSON to build/ directory</li>
      <li>Deploy: Pushes the local code to SAP Customer Data Cloud</li>
      <li>Local Development: Web SDK, Screen-Sets, E-mail Templates</li>
      <li>Configurations with version control: Policies, Schema, Consents</li>
    </ul>
  </li>
  <li>
    <p>
      <strong>Technical</strong>
    </p>
    <ul>
      <li>Use the SAP Customer Data Cloud REST API to pull and push code and configurations</li>
      <li>Use Git for version control, code reviews and integration with quality insurance tools (Sonar, Checkmarx, Mend)</li>
      <li>Provide unit and e2e code testing tools (Jest, Cypress)</li>
      <li>Provide a file structure that enables code separation</li>
      <li>Build tools that enable the use of modern JavaScript ES6 and bundling of the different files (Babel, Mustache and Custom scripts)</li>
      <li>Provide tools for automatic code formatting (Prettier)</li>
      <li>Local development with live preview (light-server)</li>
    </ul>
  </li>
</ul>
<p>
  <ac:image>
    <ri:attachment ri:filename="image-2023-6-21_18-9-20.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <strong>Recommendations</strong>
</p>
<ul>
  <li>A large amount of SAP Customer Data Cloud projects developed by SAP have poor code quality with bad formatting. </li>
  <li>It becomes hard to maintain features developed with JavaScript that have some degree of complexity</li>
  <li>It’s not possible to have version control for SAP Customer Data Cloud many configurations</li>
  <li>For first release, involve customers that want to improve the code quality and organization (Nestlé, KulturPass)</li>
</ul>
<p>In this project we should adapt as much as possible the Quality Framework :<span> </span>
  <a href="https://wiki.one.int.sap/wiki/pages/viewpage.action?pageId=2866321007">C/4 Commerce Quality Framework</a>
</p>
<p>More info about SAP Customer Data Cloud:<span> </span>
  <a class="external-link" href="https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/2da86a02352940de9e0946bc7f1b4e53/4d83300f0ac949828f9604a8abb44065.html?locale=en-US&amp;state=DRAFT" rel="nofollow" style="text-align: left;">https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/2da86a02352940de9e0946bc7f1b4e53/4d83300f0ac949828f9604a8abb44065.html?locale=en-US&amp;state=DRAFT</a>
</p>
<p>
  <br/>
</p>
