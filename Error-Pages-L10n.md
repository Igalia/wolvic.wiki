<!-- From the androidcomponents_strings.xml file -->
# androidcomponents_strings.xml
## mozac_browser_errorpages_page_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The default document title of an error page (i.e., the contents of the <strong>title</strong> tag).</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The browser window title should be:<br>
        <strong>Problem loading page</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_page_refresh
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The button that appears at the bottom of an error page.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The button at the bottom of the page should have the text:<br><strong>Try Again</strong></li></ol>
  </dd>
</dl>

## mozac_browser_errorpages_generic_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The document title and heading of an error page shown when a website cannot be loaded for an unknown reason.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The title of the page should be:<br>
        <strong>Cannot Complete Request</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_generic_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website cannot be loaded for an unknown reason.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>Additional information about this problem or error is currently unavailable.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_security_ssl_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website sends back unusual and incorrect credentials for an SSL certificate.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a>.</li>
      <li>Press <strong>Revoked</strong></li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The title of the page should be:<br>
        <strong>Secure Connection Failed</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_security_ssl_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website sends back unusual and incorrect credentials for an SSL certificate.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a>.</li>
      <li>Press <strong>Revoked</strong></li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The page you are trying to view cannot be shown because the authenticity of the received data could not be verified.<br>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_security_bad_cert_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website sends has an invalid or expired SSL certificate.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a>.</li>
      <li>Press <strong>Expired</strong></li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The title of the page should be:<br>
        <strong>Secure Connection Failed</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_security_bad_cert_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website sends has an invalid or expired SSL certificate.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a>.</li>
      <li>Press <strong>Self-signed</strong></li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>This could be a problem with the server’s configuration, or it could be someone trying to impersonate the server.<br>If you have connected to this server successfully in the past, the error may be temporary, and you can try again later.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_interrupt_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when the user's network connection is interrupted while connecting to a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a>.</li>
      <li>Press <strong>Self-signed</strong></li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>The connection was interrupted</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_interrupt_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the user's network connection is interrupted while connecting to a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser connected successfully, but the connection was interrupted while transferring information. Please try again.<br>The site could be temporarily unavailable or too busy. Try again in a few moments.<br>If you are unable to load any pages, check your device’s data or Wi-Fi connection.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_timeout_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website takes too long to load.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>The connection has timed out</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_timeout_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website took long to load.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The requested site did not respond to a connection request and the browser has stopped waiting for a reply.<br>Could the server be experiencing high demand or a temporary outage? Try again later.<br>Are you unable to browse other sites? Check the computer’s network connection.<br>Is your computer or network protected by a firewall or proxy? Incorrect settings can interfere with Web browsing.<br>Still having trouble? Consult your network administrator or Internet provider for assistance.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_connection_failure_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website could not be reached.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Unable to connect</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_connection_failure_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website could not be reached.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site could be temporarily unavailable or too busy.<br>Try again in a few moments. If you are unable to load any pages, check your device’s data or Wi-Fi connection.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_socket_type_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website responds in an unexpected way and the browser cannot continue.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Unexpected response from server</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_socket_type_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website responds in an unexpected way and the browser cannot continue.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site responded to the network request in an unexpected way and the browser cannot continue.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_redirect_loop_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when the browser gets stuck in an infinite loop when loading a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>The page isn’t redirecting properly</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_redirect_loop_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the browser gets stuck in an infinite loop when loading a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser has stopped trying to retrieve the requested item. The site is redirecting the request in a way that will never complete.<br>Have you disabled or blocked cookies required by this site?<br>If accepting the site’s cookies does not resolve the problem, it is likely a server configuration issue and not your computer.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_offline_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a website cannot be loaded because the browser is in offline mode.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Offline Mode</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_offline_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a website cannot be loaded because the browser is in offline mode.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser is operating in its offline mode and cannot connect to the requested item.<br>Is the computer connected to an active network?<br>Press “Try Again” to switch to online mode and reload the page.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_port_blocked_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when the browser prevents loading a website on a restricted port.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Port restricted for security reasons</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_port_blocked_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the browser prevents loading a website on a restricted port.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The requested address specified a port (e.g., <q>mozilla.org:80</q> for port 80 on mozilla.org) normally used for purposes <em>other</em> than Web browsing. The browser has canceled the request for your protection and security.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_reset_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when the Internet connection is disrupted while loading a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>The connection was reset</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_net_reset_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Internet connection is disrupted while loading a website.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The network link was interrupted while negotiating a connection. Please try again.<br>The site could be temporarily unavailable or too busy. Try again in a few moments.<br>If you are unable to load any pages, check your device’s data or Wi-Fi connection.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unsafe_content_type_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when the browser refuses to load a type of file that is considered unsafe.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Unsafe File Type</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unsafe_content_type_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the browser refuses to load a type of file that is considered unsafe.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_corrupted_content_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when when a file cannot be loaded because of a detected data corruption.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Corrupted Content Error</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_corrupted_content_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a file cannot be loaded because of a detected data corruption.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The page you are trying to view cannot be shown because an error in the data transmission was detected.<br>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_content_crashed_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when a file cannot be loaded because the content crashed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Content crashed</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_content_crashed_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a file cannot be loaded because the content crashed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong></strong></li>
  </ol>
  </dd>
</dl>

## mozac_browser_errorpages_corrupted_content_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The errr message shown when a file cannot be loaded because the content crashed.</dd>
      <li> The page you are trying to view cannot be shown because an error in the data transmission was detected.<br>
        <strong>The page you are trying to view cannot be shown because an error in the data transmission was detected.<br>Please contact the website owners to inform them of this problem.</strong></li>

  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The page you are trying to view cannot be shown because an error in the data transmission was detected.<br>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_invalid_content_encoding_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the content encoding is not valid.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Content Encoding Error</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_invalid_content_encoding_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a the content encoding is not valid.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The page you are trying to view cannot be shown because it uses an invalid or unsupported form of compression.<br>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_host_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the host name cannot be resolved.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Address Not Found</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_host_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a the host name cannot be resolved.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser could not find the host server for the provided address.<br>Check the address for typing errors such as<br>ww.example.com instead of<br>www.example.com.<br>If you are unable to load any pages, check your device’s data or Wi-Fi connection.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_malformed_uri_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the URL is malformed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Invalid Address</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_malformed_uri_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the URL is malformed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The provided address is not in a recognized format. Please check the location bar for mistakes and try again.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_malformed_uri_title_alternative
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the URL is malformed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>The address isn’t valid</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_malformed_uri_message_alternative
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the URL is malformed.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>Web addresses are usually written like http://www.example.com/<br>
        Make sure that you’re using forward slashes (i.e. /).</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_protocol_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the URL contains an unknown protocol (e.g., `https://` or `https://`).</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Unknown Protocol</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_protocol_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the URL contains an unknown protocol (e.g., `https://` or `https://`).</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The address specifies a protocol (e.g., <q>wxyz://</q>) the browser does not recognize, so the browser cannot properly connect to the site.<br>Are you trying to access multimedia or other non-text services? Check the site for extra requirements.<br>Some protocols may require third-party software or plugins before the browser can recognize them.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_file_not_found_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when a file cannot be found.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="file:///sdcard/abc">file:///sdcard/abc</a>.</li>
      <li>Allow external storage access permission.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>File Not Found</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_file_not_found_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when a file cannot be found.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="file:///sdcard/abc">file:///sdcard/abc</a>.</li>
      <li>Allow external storage access permission.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>Could the item have been renamed, removed, or relocated?<br>Is there a spelling, capitalization, or other typographical error in the address?<br>Do you have sufficient access permissions to the requested item?</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_file_access_denied_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the access to a file has been denied.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="file:///sdcard/">file:///sdcard/</a>.</li>
      <li>Don't allow external storage access permission.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Access to the file was denied</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_file_access_denied_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the access to a file has been denied.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="file:///sdcard/">file:///sdcard/</a>.</li>
      <li>Don't allow external storage access permission.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>It may have been removed, moved, or file permissions may be preventing access.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_proxy_connection_refused_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the proxy server refuses the connection.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Set up a proxy.</li>
      <li>Block <a href="https://mozilla.org/">https://mozilla.org/</a> in the proxy.</li>
      <li>Set up the proxy on the device.</li>
      <li>Open the app.</li>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://mozilla.org/">https://mozilla.org/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Proxy Server Refused Connection</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_proxy_connection_refused_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the proxy server refuses the connection.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Set up a proxy.</li>
      <li>Block <a href="https://mozilla.org/">https://mozilla.org/</a> in the proxy.</li>
      <li>Set up the proxy on the device.</li>
      <li>Open the app.</li>
      <li>Press the URL bar.</li>
      <li>Enter the following URL: <a href="https://mozilla.org/">https://mozilla.org/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser is configured to use a proxy server, but the proxy refused a connection.<br>Is the browser’s proxy configuration correct? Check the settings and try again.<br>Does the proxy service allow connections from this network?<br>Still having trouble? Consult your network administrator or Internet provider for assistance.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_proxy_host_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the proxy server reports a host error.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Set up a proxy.</li>
      <li>Set up the proxy on the device.</li>
      <li>Open the app.</li>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Proxy Server Not Found</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_proxy_host_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the proxy server reports a host error.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Set up a proxy.</li>
      <li>Set up the proxy on the device.</li>
      <li>Open the app.</li>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a>.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The browser is configured to use a proxy server, but the proxy could not be found.<br>Is the browser’s proxy configuration correct? Check the settings and try again.<br>Is the computer connected to an active network?<br>Still having trouble? Consult your network administrator or Internet provider for assistance.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_browsing_malware_uri_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the Safe Browsing engine detects a malware site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Malware site issue</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_browsing_malware_uri_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Safe Browsing engine detects a malware site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    N/A
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site at %1$s has been reported as an attack site and has been blocked based on your security preferences.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_browsing_unwanted_uri_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the Safe Browsing engine detects a site serving unwanted software.</dd>
  <dt><strong>STRs</strong></dt>
  <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a unwanted software warning:</strong> link.</li>
  </ol>
  <dt><strong>Expected Result</strong></dt>
  <ol>
      <li>The title of the page should be:<br>
        <strong>Unwanted site issue</strong></li>
  </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_browsing_unwanted_uri_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Safe Browsing engine detects a site serving unwanted software.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a unwanted software warning:</strong> link.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site at https://testsafebrowsing.appspot.com/s/unwanted.html has been reported as serving unwanted software and has been blocked based on your security preferences.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_harmful_uri_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the Safe Browsing engine detects a harmful site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a malware warning:</strong> link.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Harmful site issue</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_harmful_uri_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Safe Browsing engine detects a harmful site.</dd>
  <dt><strong>STRs</strong></dt>
  <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a malware warning:</strong> link.</li>
  </ol>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site at testsafebrowsing.appspot.com has been reported as a potentially harmful site and has been blocked based on your security preferences.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_unknown_proxy_host_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Safe Browsing engine detects a harmful site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a malware warning:</strong> link.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>The site at https://testsafebrowsing.appspot.com/s/malware.html has been reported as a potentially harmful site and has been blocked based on your security preferences.</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_phishing_uri_title
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The heading of the error page shown when the Safe Browsing engine detects a phishing site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a phishing warning:</strong> link.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>The title of the page should be:<br>
        <strong>Deceptive site issue</strong></li>
    </ol>
  </dd>
</dl>

## mozac_browser_errorpages_safe_phishing_uri_message
<dl>
  <dt><strong>Description</strong></dt>
  <dd>The error message shown when the Safe Browsing engine detects a phishing site.</dd>
  <dt><strong>STRs</strong></dt>
  <dd>
    <ol>
      <li>Press the URL bar.</li>
      <li>Enter a nonexistent URL: <a href="https://testsafebrowsing.appspot.com/">https://testsafebrowsing.appspot.com/</a>.</li>
      <li>Press the <strong>Should show a phishing warning:</strong> link.</li>
    </ol>
  </dd>
  <dt><strong>Expected Result</strong></dt>
  <dd>
    <ol>
      <li>An error page should be displayed.</li>
      <li>The body of the page should be:<br>
        <strong>This web page at https://testsafebrowsing.appspot.com/s/phishing.html has been reported as a deceptive site and has been blocked based on your security preferences.</strong></li>
    </ol>
  </dd>
</dl>
