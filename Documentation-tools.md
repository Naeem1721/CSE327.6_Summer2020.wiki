**We use Larecipe for documentation**


Larecipe installation
<br>
Our project name BasicNeed Management so first we have to go our project forder and then go command prompt type _laravel new documen_<br>
 Then install the package via composer.<br>
composer require binarytorch/larecipe_<br>
 
Then run the install command.<br>
php artisan larecipe:install_<br>

Visit your app domain with /docs endpoint. That's it.<br>


Example<br>
# SeeReview

---



<a name="section-1"></a>
## First Section
```php
namespace App\Http\Controllers\Frontend;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;
use App\Models\Review;
```

* ReviewsController class extends Controller class

```php
class ReviewsController extends Controller
{
```
    
     * Display a listing of Reviews.
     
     * @return \Illuminate\Http\Response
```php
    public function index()
    {
        if (! Gate::allows('product_category_access')) {
            return abort(401);
        }

        $reviews = Review::with(['product', 'user'])->get();

        return view('frontend.pages.review', compact('reviews'));
    }
    ```
    
     * Store a newly created Review in storage.
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
```php  
    public function store(Request $request)
    {
        Review::create($request->all() + ['user_id' => auth()->id()]);
        return redirect()->route('Model.products.show', $request->product_id);
    }
```     
    
     * Remove Review from storage.
     * @param  int  $id
     * @return \Illuminate\Http\Response
```php   
    public function destroy($id)
    {
        if (! Gate::allows('product_category_delete')) {
            return abort(401);
        }
        $review = Review::findOrFail($id);
        $review->delete();

        return redirect()->route('admin.reviews.index');
    }
    

    
     
     
    
    }
}
``` 
![Documentation](https://github.com/Naeem1721/CSE327.6_Summer2020/blob/master/documentation.PNG)