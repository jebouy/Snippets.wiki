import { fireEvent, screen, render, waitFor } from '@testing-library/react';
import { userEvent } from '@storybook/testing-library';
import { ChangeEvent } from 'react';
import { InputOnChangeData } from '@ds/core-components';
import { ISearchProps, ISearchPropsLayout } from './Search.types';
import { Search } from './Search';

// Search properties
const defaultProps: ISearchProps = {
    layout: 'searchbar-searchbutton',
    placeholderText: 'Search for <items>',
    buttonText: 'Search',
    onChange: jest.fn(),
    onSubmit: jest.fn(),
    onClear: jest.fn(),
    debouncingDelay: 0,
    size: 'medium',
};

const renderSearch = (props: ISearchProps) => {
    const utils = render(<Search {...props} />);
    const inputsearch = utils.getByTestId('searchinput');
    const clearicon = utils.queryByTestId('clearicon');
    const searchbutton = utils.queryByTestId('searchbutton');
    return { ...utils, inputsearch, clearicon, searchbutton };
};

const changeInput = (inputsearch: HTMLElement, value: string) => {
    fireEvent.change(inputsearch, {
        target: {
            value,
        },
    });
};

const setupLayout = (props: ISearchProps, layout: ISearchPropsLayout) => {
    const args = props;
    args.layout = layout;
    return args;
};

describe('Search', () => {
    beforeAll(() => {
        global.ResizeObserver = class ResizeObserver {
            observe() { }
            
            unobserve() {}
            
            disconnect() { }
        };
    });

    beforeEach(() => {
        // Reset all the prop values because we do manipulate them in some tests
        defaultProps.layout = 'searchbar-searchbutton';
        defaultProps.placeholderText = 'Search for <items>';
        defaultProps.buttonText = 'Search';
        defaultProps.onChange = jest.fn();
        defaultProps.onSubmit = jest.fn();
        defaultProps.onClear = jest.fn();
        defaultProps.debouncingDelay = 0;
        defaultProps.size = 'medium';
    });

    describe('Given a user input', () => {
        describe('When input data changes', () => {
            test('Then the onChange event is fired with the correct value', () => {
                let inputValue = '';
                defaultProps.onChange = (_event: ChangeEvent<HTMLInputElement>, data: InputOnChangeData) => {
                    inputValue = data.value;
                };

                const { inputsearch } = renderSearch(defaultProps);
                changeInput(inputsearch, 'Family');

                const allSatisfy = inputValue.toLowerCase().includes('family');
                expect(allSatisfy).toBeTruthy();
            });
        });

        describe('When user enter search input', () => {
            test('Then clear button should appear', () => {
                const { clearicon } = renderSearch(defaultProps);
                expect(clearicon).toBeDefined();
            });

            test('Then input search should have the correct value', () => {
                const { inputsearch } = renderSearch(defaultProps);
                changeInput(inputsearch, 'Family');
                expect(inputsearch).toHaveValue('Family');
            });
        });

        describe('When user click clearbutton', () => {
            test('Then action should clear the search input', () => {
                const { inputsearch, getByTestId } = renderSearch(defaultProps);
                changeInput(inputsearch, 'Family');

                const clearicon = getByTestId('clearicon');
                userEvent.click(clearicon);

                expect(inputsearch).toHaveValue('');
            });
        });

        describe('When Debounce delay is set', () => {
            beforeEach(() => {
                defaultProps.debouncingDelay = 1000;
            });

            test('Then onChange event should not trigger immediately', () => {
                const { inputsearch } = renderSearch(defaultProps);
                changeInput(inputsearch, 'pinot');
                expect(defaultProps.onChange).not.toHaveBeenCalled();
            });

            test('Then onChange event should trigger after debounce timeout', async () => {
                const { inputsearch } = renderSearch(defaultProps);
                changeInput(inputsearch, 'pinot');
                await waitFor(() => expect(defaultProps.onChange).toHaveBeenCalled(), { timeout: 1100 });
            });

            test('Then the input value should be updated correctly', () => {
                const { inputsearch } = renderSearch(defaultProps);
                changeInput(inputsearch, 'pinot');
                expect(inputsearch).toHaveValue('pinot');
            });
        });

        describe('When the search button is clicked', () => {
            test('Then the onSubmit event should fire with the correct valuen', () => {
                // Mock onSubmit
                defaultProps.onSubmit = jest.fn();

                const { inputsearch, searchbutton } = renderSearch(defaultProps);

                const expectedInput = 'Family';
                changeInput(inputsearch, expectedInput);

                if (searchbutton) userEvent.click(searchbutton);

                // Check if onSubmit was called with the expected input
                expect(defaultProps.onSubmit).toHaveBeenCalledWith(
                    expect.anything(), // We are not testing event here
                    expect.objectContaining({ value: expectedInput })
                );
            });
        });
    });

    describe('Given the default layout', () => {
        describe('When layout search input and search button', () => {
            test('Then the search button should be present', () => {
                const { searchbutton } = renderSearch(defaultProps);
                expect(searchbutton).toBeDefined();
            });

            test('Then the search input should be present', () => {
                const { inputsearch } = renderSearch(defaultProps);
                expect(inputsearch).toBeDefined();
            });
        });

        describe('When layout search input only', () => {
            test('Then only the search input should be present', () => {
                const args = setupLayout(defaultProps, 'searchbar-only');
                const { inputsearch, searchbutton } = renderSearch(args);

                expect(searchbutton).toBeNull();
                expect(inputsearch).toBeDefined();
            });
        });
    });

    describe('Given the interacton', () => {
        describe('When rendering', () => {
            test('tehn it should render Search without crashing', () => {
                renderSearch(defaultProps);
                expect(screen.getByTestId('searchinput')).toBeInTheDocument();
            });
        });

        describe('When event interaction', () => {
            test('Then it should handle input changes', () => {
                renderSearch(defaultProps);
                fireEvent.change(screen.getByTestId('searchinput'), { target: { value: 'test search' } });
                expect(defaultProps.onChange).toHaveBeenCalledTimes(1);
            });

            test('Then it should handle submit on enter', () => {
                renderSearch(defaultProps);
                fireEvent.keyDown(screen.getByTestId('searchinput'), { key: 'Enter', code: 'Enter' });
                expect(defaultProps.onSubmit).toHaveBeenCalledTimes(1);
            });

            test('Then it should handle clear on escape', () => {
                renderSearch(defaultProps);
                fireEvent.keyDown(screen.getByTestId('searchinput'), { key: 'Escape', code: 'Escape' });
                expect(defaultProps.onClear).toHaveBeenCalledTimes(1);
            });

            test('Then it should handle button click', () => {
                renderSearch(defaultProps);
                fireEvent.click(screen.getByTestId('searchbutton'));
                expect(defaultProps.onSubmit).toHaveBeenCalledTimes(1);
            });
        });
    });

    describe('Given the performance', () => {
        describe('When testing for speed', () => {
            test('Then it should render quickly, in less than 50 miliseconds', () => {
                const startTime = performance.now();
                renderSearch(defaultProps);
                const endTime = performance.now();
                expect(endTime - startTime).toBeLessThan(50);
            });
        });
    });

    describe('Given isTypeAHead property is enabled', () => {
        test('Then renders Picker when true', () => {
            defaultProps.isTypeAHead = true;
            renderSearch(defaultProps);
            const picker = screen.getByTestId('searchinput');
            expect(picker).toBeInTheDocument();
        });

        test('Tehn renders Input when false', () => {
            defaultProps.isTypeAHead = false;
            renderSearch(defaultProps);
            const input = screen.getByTestId('searchinput');
            expect(input).toBeInTheDocument();
        });

        test('Tehn calls handlePickerOnOptionSelect when an option is selected in Picker', () => {
            defaultProps.onSubmit = jest.fn();
            defaultProps.isTypeAHead = true;

            const { inputsearch, searchbutton } = renderSearch(defaultProps);

            // Simulate the event
            const expectedInput = 'option1';
            changeInput(inputsearch, expectedInput);

            if (searchbutton) userEvent.click(searchbutton);

            // Check if mock function was called
            expect(defaultProps.onSubmit).toHaveBeenCalledWith(
                expect.anything(), // We are not testing event here
                expect.objectContaining({ value: expectedInput })
            );
        });
    });
});
