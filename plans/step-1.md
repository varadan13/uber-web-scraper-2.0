### Prompt

You are a senior Go engineer.

Write a complete Go CLI program that:

1. Accepts a URL from the command line.

2. Launches a headless browser session using Chromedp.

3. Navigates to the provided URL.

4. Waits until the page is fully loaded.

5. Executes the following JavaScript in the page context:

   `$$("a").map(a => a.href).filter(href => href.includes("store"))`

6. Collects the result into a Go slice.

7. Prints the matching URLs to the terminal.

8. Displays a loading spinner in the terminal while the page is loading.

9. Handles Ctrl+C gracefully.

10. Exits cleanly after printing results.

Requirements:

* Use the Chromedp library.

* Use proper context cancellation.

* Include full working code.

* Make the spinner run concurrently.

* Keep the implementation production-quality and idiomatic Go.

* Do not omit imports.

* The program must be runnable with:

  `go run main.go <url>`

* Include installation instructions (`go mod init`, `go get`).

* Add optional improvements section at the end.

Output only the final Go code and necessary instructions. Do not explain unrelated concepts.

