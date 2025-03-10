Welcome to the svelte-dating-app wiki!
code snippets


```
fetch('/profile', {
			method: 'PATCH',
			body: JSON.stringify({ favoriteProfiles: loggedInProfile.favoriteProfiles }),
			headers: {
				'Content-Type': 'application/json'
			}
		})
		.then(res => res.json())
		.then ((json: ProfileParams) => {
			console.log('updated',json)
			currentProfile.set(new Profile(json));
		}) ;
```


```
export const GET: RequestHandler = () => {
    return new Response(JSON.stringify(profileA));
};

export const PATCH: RequestHandler = ({ request }) => {
    profileA = { ...profileA, ...request.body };

    return new Response(JSON.stringify(profileA));
};
```

