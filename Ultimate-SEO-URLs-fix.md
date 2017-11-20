I received a report about this extension colliding with Ultimate SEO URLs extension for phpBB 3.2 (I even didn't know that USU extension was compatible with phpBB 3.2).

Dealing with the issue I managed to get a JS that is able to deal with it and replicate needed steps in AJAX to make it work.

With this fix all messages will be suppressed. You can modify it to show that messages at these points:

`// You can see response message as: response.MESSAGE_TEXT`

You need to add this script anywhere (modify template files, add in any ad management extension, etc). You can use Advertisement Management approved extension to do so, https://www.phpbb.com/customise/db/extension/ads/

```
$(document).ready(function () {
	function sendThanksQuery(e) {
		var url = $(this).attr('href'), requestType = false;
		if (url.indexOf("&rthanks=") > 0) {
			requestType = 'rthanks'
			var partsString = $(this).attr('href').replace(/.*&rthanks=([0-9]+)&to_id=([0-9]+)&from_id=([0-9]+).*/, '$1,$2,$3');
		} else if (url.indexOf("?rthanks=") > 0) {
			requestType = 'rthanks'
			var partsString = $(this).attr('href').replace(/.*\?rthanks=([0-9]+)&to_id=([0-9]+)&from_id=([0-9]+).*/, '$1,$2,$3');
		} else if (url.indexOf("&thanks=") > 0) {
			requestType = 'thanks'
			var partsString = $(this).attr('href').replace(/.*&thanks=([0-9]+)&to_id=([0-9]+)&from_id=([0-9]+).*/, '$1,$2,$3');
		} else if (url.indexOf("?thanks=") > 0) {
			requestType = 'thanks'
			var partsString = $(this).attr('href').replace(/.*\?thanks=([0-9]+)&to_id=([0-9]+)&from_id=([0-9]+).*/, '$1,$2,$3');
		} else {
			return;
		}
		$(e).stop();
		if (partsString) {
			var parts = partsString.split(',');
			if (parts && parts.length === 3) {
				var data = {to_id: parts[1], from_id: parts[2]};
				data[requestType] = parts[0];
				$.ajax({
					url: document.location.href,
					type: 'POST',
					dataType: 'json',
					data: data
				}).done(function (response) {
					if (response.S_CONFIRM_ACTION) { // Rthanks confirm
						if (response.S_CONFIRM_ACTION.indexOf("&confirm_key=") > 0) {
							var confirm_key = response.S_CONFIRM_ACTION.replace(/.*&confirm_key=([^&]+)&.*/, '$1');
							if (confirm_key) {
								data.confirm_key = confirm_key;
								data.confirm = response.YES_VALUE;
								data.confirm_uid  = parts[2];
								$.ajax({
									url: response.S_CONFIRM_ACTION,
									type: 'POST',
									dataType: 'json',
									data: data
								}).done(function (response) {
									// You can see response message as: response.MESSAGE_TEXT
									location.reload();
								});
							}
						}
					} else {
						// You can see response message as: response.MESSAGE_TEXT
						location.reload();
					}
				});
				return false;
			}
		}
	}

	$.each($('a'), function (i, e) {
		var $e = $(e);
		if ($e.attr('id') && $e.attr('id').indexOf('thanks') > 0) {
			$e.on('click', sendThanksQuery);
		}
	});
});
```