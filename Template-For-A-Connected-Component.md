```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { shallow, configure } from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';
import _ from 'lodash';

import { MyComponent, mapStateToProps, mapDispatchToProps } from '../MyComponent';

configure({ adapter: new Adapter() });

describe('MyComponent tests', () => {
    let state, props, wrapper, instance;
    const setInstanceAndWrapper = (_props = {}, _state = {}) => {
        state = _.assign(
            {},
            {
                stateProperty1: true,
                stateProperty2: false
            },
            _state
        );
        props = _.assign({},
            {
                propProperty1: true,
                propProperty2: false
            },
            _props
        );
        wrapper = shallow(
            <MyComponent
                {..._.assign(
                    {},
                    props,
                    mapStateToProps(state, props),
                    mapDispatchToProps(jasmine.createSpy('dispatch'))
                )}
            />
        );
        instance = wrapper.instance();
        // only include if the component sets an initial state in its constructor
        wrapper.setState({
            party: 'Yep'
        });
    };

    beforeEach(() => {
        setInstanceAndWrapper();
    });

    describe('mapStateToProps', () => {
        it('should map state to props', () => {
            expect(mapStateToProps(state, props)).toEqual({
                stateProperty1: true,
                stateProperty2: false
            });
        });
    });

    describe('mapDispatchToProps', () => {
        it('should map dispatch to props', () => {
            const dispatch = jest.fn();
            expect(JSON.parse(JSON.stringify(mapDispatchToProps(dispatch)))).toEqual(
                JSON.parse(JSON.stringify({ myAction: () => {} }))
            );
        });
    });

    describe('render', () => {
        it('should render correctly', () => {
            expect(wrapper).toMatchSnapshot();
        });
    });
});
```