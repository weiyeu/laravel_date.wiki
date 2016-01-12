<?php
namespace App\Library;
use Illuminate\Http\Request;

trait ImageProcessor
{
	/**
     * crop image
     *
     * @param  string $imagePathname
     * @param  string $prefix
     * @param  array  $selection
     * @return array 
     */
	protected function cropImage($imagePathname, $prefix, $selection){
		// $destinationPath
		$destinationPath = storage_path('resource/' . $prefix);
		// checkImage and get type
		$type = checkImage($imagePathname);
		// generate image name
		$imageName = generateImageName($prefix,$type);
		// create image resource
		$imageResource = createImageResource($imagePathname,$type);
		// crop image resource
		$imageCroppedResource = imagecrop($imageResource,$selection);
		// save image to destination
		imagejpeg($imageCroppedResource,$destinationPath . $imageName);
		// image url 
		$imageUrl = url('resource/'. $prefix . $imageName);

		return [
		'imgPathname' => $destinationPath . $imageName,
		'imgUrl' => $imageUrl
		];
	}
	/**
     * generate image name
     *
     * @param  File   $imageFile
     * @param  string $prefix
     * @return array
     */
	protected function moveImage($imageFile, $prefix){
		// destinationName
		$destinationPath = storage_path('resource/' . $prefix);
		// generate image name
		$imageName = generateImageName($prefix,$type);
		// move image to destination
		$movedImageFile = $imageFile->move($destinationPath,$imageName);
		// get movedImageFilePathname
		$movedImagePathname = $movedImageFile->getPathname();
		// url 
		$movedImageUrl = url('resource/' . $prefix . $imageName);

		return [
		'imgPathname' => $movedImagePathname,
		'imgUrl' => $movedImageUrl
		];
	}
    /**
     * generate image name
     *
     * @param  string $prefix
     * @param  int    $type
     * @return string 
     */
    protected function generateImageName($prefix, $type)
    {
    	return $file_name = date('Y-m-d-H-i-s') . uniqid($prefix) . $extension;
    }
    /**
     * Check the image is real image file or not.
     *
     * @param  string  $imgPathname
     * @return bool|int 
     */
    protected function checkImage($imgPathname)
    {
    	if(fail){
    		return false;
    	}
    	else{
    		return $type;
    	}
    }
    /**
     * create image resource
     *
     * @param  string  $imgPathname
     * @param  int     $imgType
     * @return bool|resource
     */
    protected function createImageResource($imgPathname, $imgType)
    {
    	$imageResource = imagecreatefromjpeg($imgPathname);

    	if(fail){
    		return false;
    	}
    	else{
    		return $imageResource;
    	}
    }
}