What was the most "painful" part of building this without a framework?
The most painful part was manually handling everything ourselves, such as routing, parsing requests, collecting data chunks, and sending responses. Frameworks usually automate these tasks, making development much easier.

Why do you think we need to manually collect "chunks" of data in the POST route?
HTTP request bodies are sent as streams, so the data may arrive in multiple pieces (chunks). We collect all the chunks and combine them before parsing the data to ensure we receive the complete request body.

What HTTP status code did we return when a task was successfully created, and why?
We returned 201 Created because it is the standard HTTP status code indicating that a new resource (the task) was successfully created on the server.

If you had to add a DELETE route, what would the code look like? (Pseudo-code)

if (req.method === "DELETE" && req.url.startsWith("/tasks/")) {
    const id = getTaskId(req.url);

    // Find and remove the task
    deleteTaskById(id);

    res.writeHead(204); // No Content
    res.end();
}
