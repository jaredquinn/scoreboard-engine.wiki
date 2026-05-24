
For OBS and other systems using a web input; Scoreboard Engine provides a simple Javascript library and hosting for your HTML title.

## Create the HTML Title

Refer to the HTML pages in the `examples` directory for demonstrations.

Copy this example to your `pages` directory and update it according to your needs.

To handle the live updates from the scoreboard engine, ensure the JS library is included in your page:

```
<script src="/scoreboard.js"></script>
```

To update an element's content with a value from the scoreboard engine simply add the attribute `data-bind=widget_id` to the HTML element; e.g.

```
<div class="score homescore">
   <span data-bind="home_score"></span>
</div>
```

Pages in the /pages folder are served at http://localhost:3000/pages/...

## Add as Browser Input to OBS

Add a "Browser" input to your OBS Scene:

<img alt="image" src="https://github.com/user-attachments/assets/1e8180d1-2be9-4876-af95-d13821563446" />

Set the URL to your filename in the `pages` folder.

