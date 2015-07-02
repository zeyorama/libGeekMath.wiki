# Vec2f
This class contains the `x` and `y` coordinates.

## Operators
*This operators return a new Vec2f instance*  
`operator +( const float summand ) const` - Add `summand` to `x` and `y`  
`operator +( const Vec2f& summand ) const` - Add `summand` component-wise  
`operator -( const float subtrahend ) const` - Subtract `x` and `y` by `subtrahend`  
`operator -( const Vec2f& subtrahend ) const` - Subtract component-wise by `subtrahend`  
`operator *( const float factor ) const` - Multiply `x` and `y` with `factor`  
`operator *( const Vec2f& factor ) const` - Multiply `factor` component-wise  
`operator /( const float dividend ) const` - Divide `x` and `y` by `dividend`, if `dividend` is zero, no division is taken  
`operator ==( const Vec2f& expr ) const` - Compares this vector with another for equality  
`operator !=( const Vec2f& expr ) const` - Compares this vector with another for inequality  
`operator []( unsigned int i ) const` - Access the `x` or `y` component by an index of **0** or **1**  

*This operators changes the instance and returning a reference of it*  
`operator +=( const float summand )` - Add `summand` to this vectors `x` and `y` components  
`operator +=( const Vec2f& summand )` - Add `summand` component-wise to this vector  
`operator -=( const float subtrahend )` - Subtract `subtrahend` from this vectors `x` and `y` components  
`operator -=( const Vec2f& subtrahend )`- Subtract `subtrahend` component-wise from this vector  
`operator *=( const float factor )` - Multipy this vectors `x` and `y` components with factor  
`operator *=( const Vec2f& factor )` - Multiply this vectors `x` and `y` components with factor component-wise  
`operator /=( const float dividend )` - Divide this vectors `x` and `y` components by dividend, if `dividend` is zero, no division is taken  
`operator []( unsigned int i )` - Access the `x` or `y` component by an index of **0** or **1** as reference  