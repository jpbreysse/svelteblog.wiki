# See the changes:

Line 4: import { PUBLIC_APP_NAME } from '$env/static/public'; ✅ Added
Line 24: <a href="/">{PUBLIC_APP_NAME}</a> ✅ Changed from "UserApp"

// BEFORE:
export let data;

// AFTER:
import { PUBLIC_APP_NAME, PUBLIC_APP_DESCRIPTION } from '$env/static/public';
export let data;

