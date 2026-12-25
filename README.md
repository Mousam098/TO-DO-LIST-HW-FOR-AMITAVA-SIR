# Task list in Flask

A small exercise in handling form submissions, rendering Jinja templates and redirecting after an edit.

[Routes](app.py) · [Task list](templates/index.html) · [Edit form](templates/edit_task.html) · [Styles](static/style.css)

## Try the edit flow

```bash
python -m pip install Flask
python -m flask --app app run
```

1. Open [the local app](http://127.0.0.1:5000/) and select **Edit** on the seeded “Learn Flask” task.
2. Change its priority or status. Submitting the form sends a POST to `/edit/1` and redirects to the list.
3. Delete the task, then restart the server to restore the example.

## Scope

Tasks are stored in a Python list for the life of the process. The [add form](templates/add_task.html) exists, but the linked `/add` route is missing. Deletion currently uses GET. Keep this exercise local until deletion uses a protected POST request and unknown task IDs are handled.
